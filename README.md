# Middleware-and-Stack
🛠️ Setup and Dependencies
Line(s)	Code Snippet	Explanation
1-4	
const express = require('express');


const cors = require('cors');


const Joi = require('joi');


const crypto = require('crypto');

Imports the required modules: Express for the web framework, CORS for Cross-Origin Resource Sharing control, Joi for declarative request validation, and Node's crypto for generating secure unique IDs.
5-6	
const app = express();


const PORT = 3001;

Initializes the Express application instance and defines the port.

🚨 Core Utilities & Error Handling
This section defines the foundation for standardized error reporting and safe asynchronous route handling.

1. Custom HttpError Class (RFC-7807 Compliant)
This class extends the native JavaScript Error to carry specific HTTP status and Problem Details fields, centralizing the API's error response format.

Line(s)	Code Snippet	Explanation
10	class HttpError extends Error {	Defines a custom error class inheriting from Error.
11-19	constructor(...) { ... }	The constructor takes status, title, detail, and a request instance (the request ID), aligning with the RFC 7807 standard fields.
14	this.type = /errors/${status};	Sets a default problem type URI based on the HTTP status code (e.g., /errors/400).
20	Error.captureStackTrace(this, this.constructor);	Optimizes stack trace capture by excluding the HttpError constructor itself, pointing directly to where the error was thrown.


2. Utility for Async Route Handlers
The asyncHandler is crucial for safely using async/await in Express routes.

Line(s)	Code Snippet	Explanation
25	const asyncHandler = fn => (req, res, next) => {	Defines a higher-order function that takes an async route handler function (fn).
26	Promise.resolve(fn(req, res, next)).catch(next);	Calls the async function (fn). If the promise resolves, execution continues. If it rejects (i.e., an error is thrown), it is automatically caught and passed to Express's central error handler via next(err).



➡️ Middleware Pipeline (Order Matters!)
The sequence of middleware is critical for ensuring features like logging, correlation, security, and parsing run in the correct order.

| ID | Line(s) | Code Snippet | Explanation | | :--- | :--- | :--- | | M1 | 35-41 | const requestIdMiddleware = (req, res, next) => { ... } | Request ID/Correlation: Generates a unique X-Request-Id (using crypto.randomUUID) and attaches it to the response headers and res.locals. This is essential for tracing a request through logs. Must be first. | | M2 | 43-47 | const timingStartMiddleware = (req, res, next) => { ... } | Timing Start: Records the start time using process.hrtime.bigint() for high-precision response time calculation. | | M3 | 49-65 | app.use(cors(corsOptions)); | CORS Whitelist: Configures the CORS module with a strict whitelist (allowedOrigins). Critically, it uses the HttpError class to immediately throw a 403 Forbidden error on unapproved origins, ensuring early pipeline exit for security. | | M4a | 68 | app.use(express.json({ limit: '1kb' })); | Body Parser: Parses incoming JSON bodies. It includes a small size limit (1kb) as a basic DoS/malformed body safeguard. | | M4b | 71-84 | const jsonParseErrorHandler = (err, req, res, next) => { ... } | JSON Parse Safety: An immediate error handler to catch errors from express.json(), specifically SyntaxError (e.g., malformed JSON or body too large), and convert them into a clean 400 Bad Request HttpError. | | M5 | 87-119 | const validationMiddleware = (schema) => (req, res, next) => { ... } | Validation Factory: A higher-order middleware that accepts a Joi schema. It validates req.body, req.query, and req.params. If validation fails, it throws a 400 Bad Request HttpError with validation details attached in the invalid_params extension field. |

🛣️ Test Endpoint
Line(s)	Code Snippet	Explanation
125-131	const testSchema = { ... };	Defines the Joi schema for the test route, requiring name (min 3 chars) and value (min 10).
133-152	app.post('/api/test', validationMiddleware(testSchema), asyncHandler(async (req, res) => { ... }));	The main test route, demonstrating the middleware chain: Validation (M5) → Async Route Handler (using asyncHandler).
141	if (req.body.name === 'fail') { ... }	Simulates a business logic error (e.g., resource not found) by throwing a 404 HttpError inside the async handler.
149	requestId: res.locals.requestId	Includes the request ID in the success payload for client-side correlation.

🛑 Finalizer & Error Handlers (The End of the Line)
These middleware must be placed last in the pipeline to ensure they catch all requests that fall through or result in an error.

| ID | Line(s) | Code Snippet | Explanation | | :--- | :--- | :--- | | M6 | 154-167 | app.use(timingEndMiddleware); | Timing End: Attached as the final handler before 404/Error handlers. It calculates the elapsed time from res.locals.startTime and sets the X-Response-Time-ms header. Crucially, it only runs if res.headersSent is true (meaning the route handler was successful). | | M7 | 170-179 | const notFoundHandler = (req, res, next) => { ... } | 404 Handler: Catches all requests that did not match any defined route. It converts the "not found" event into a 404 HttpError. Must be before the Centralized Error Handler. | | M8 | 182-224 | const centralizedErrorHandler = (err, req, res, next) => { ... } | Centralized Error Handler (The Catcher): The final middleware that receives all errors (next(err) calls) from the pipeline. | | 188-191 | if (err instanceof HttpError) { ... } else { ... } | Error Normalization: Checks if the error is a controlled HttpError. If not, it's an uncaught server error, which is logged and converted into a generic, safe 500 Internal Server Error HttpError. | | 204-209 | res.set('X-Response-Time-ms', elapsedMs.toFixed(2)); | Recalculates and sets the timing header, ensuring error responses also include response time. | | 213-216 | res.status(problemDetails.status).set('Content-Type', 'application/problem+json').json(problemDetails); | Sends the final, standardized RFC 7807 response with the correct application/problem+json content type. |

