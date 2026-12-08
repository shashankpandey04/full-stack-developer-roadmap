# The Full-Stack Web Developer Roadmap

### From basic Python to building, shipping, and operating real-world applications

> **Who this roadmap is for:** Someone starting with basic programming
> knowledge (even if that is only beginner-level Python) who wants to
> become a capable full-stack web developer.
>
> **End goal:** Be able to take an idea from a blank folder to a
> deployed, secure, maintainable web application: design the data model,
> build the frontend and backend, connect services, test the system,
> deploy it, monitor it, and explain the engineering decisions.

This is a learning path, not a checklist to speedrun. The order matters.
Build something at every stage. Do not move on just because you have
watched a course.

------------------------------------------------------------------------

## 1. What you are working towards

A full-stack developer understands and can work across the complete
application:

  -----------------------------------------------------------------------
  Area                                What you should eventually be able
                                      to do
  ----------------------------------- -----------------------------------
  Programming                         Break problems down, write readable
                                      code, debug, use data structures
                                      and understand control flow

  Web fundamentals                    Understand how browsers, servers,
                                      HTTP, DNS, cookies and APIs work

  Frontend                            Build responsive, accessible
                                      interfaces with HTML, CSS,
                                      JavaScript, TypeScript and React

  Backend                             Design APIs, business logic,
                                      validation, authentication,
                                      authorization and background work

  Databases                           Model relational data, write SQL,
                                      use indexes and transactions, and
                                      understand caching

  Integration                         Work with email, payments, file
                                      storage and third-party APIs safely

  Engineering practices               Use Git, tests, code review,
                                      documentation, environment
                                      configuration and sensible
                                      architecture

  Deployment                          Deploy frontend and backend,
                                      configure domains and HTTPS, manage
                                      secrets and troubleshoot production
                                      issues

  Operations                          Read logs, monitor health,
                                      investigate failures, back up data
                                      and improve reliability
  -----------------------------------------------------------------------

A useful target stack for this roadmap:

-   **Programming foundation:** Python
-   **Web foundation:** HTML, CSS, JavaScript
-   **Frontend:** TypeScript, React, Next.js
-   **Backend:** Python, FastAPI, Pydantic
-   **Primary database:** PostgreSQL and SQL
-   **Additional data tools:** Redis; MongoDB as a document-database
    option
-   **Tooling:** Git, GitHub, Linux terminal, Docker
-   **Deployment:** A managed platform or VPS first; then learn AWS
    fundamentals
-   **Testing:** pytest, API testing, frontend/component testing and
    browser-level testing

You do not need to learn every framework or cloud service. Learn the
underlying concepts deeply enough that you can transfer them.

------------------------------------------------------------------------

## 2. How to use this roadmap

### The learning rule

For every topic, follow this cycle:

1.  **Understand:** Learn what the concept solves and why it exists.
2.  **Implement:** Write a small example yourself.
3.  **Break it:** Change inputs, create errors and see what fails.
4.  **Build:** Use the concept in a project.
5.  **Explain:** Describe it in your own words without reading notes.
6.  **Revisit:** Refactor the project after learning better techniques.

### Suggested weekly routine

A sustainable routine is more useful than occasional 12-hour study
sessions.

  Activity                                        Suggested weekly time
  --------------------------------------------- -----------------------
  Learning concepts and reading documentation                4--5 hours
  Writing code and exercises                                 5--7 hours
  Project work                                               5--8 hours
  Revision, debugging and explaining concepts                   2 hours
  **Total**                                            **16--22 hours**

If you can study fewer hours, extend the timeline. If you have more
time, do not skip the practice and project work.

### Rules that will save you months

-   Do not copy a tutorial project line by line and call it your own.
-   Do not jump between Python, JavaScript, Java, Go and several
    frameworks every week.
-   Do not start with microservices, Kubernetes or complicated cloud
    architecture.
-   Do not treat a UI that looks good as proof that the application
    works.
-   Do not store passwords, API keys or payment secrets in source code.
-   Do not blindly paste AI-generated code. Be able to explain, test and
    modify every important part.
-   Read official documentation alongside tutorials.
-   Use Git from your first project, not after you become "good enough".
-   Finish and deploy small projects before starting ambitious ones.

------------------------------------------------------------------------

# Phase 0 --- Programming foundations with Python

**Suggested duration: 3--5 weeks**

If you already know basic Python, use this phase to identify gaps. Do
not spend weeks repeating things you can already do.

## 0.1 Understand how programs work

Learn:

-   What a program, source file, interpreter and runtime are
-   How code is executed
-   Variables and values
-   Basic data types: integers, floats, strings and booleans
-   Type conversion and input/output
-   Operators and expressions
-   Comments and readable naming
-   Syntax errors versus runtime errors versus logical errors

## 0.2 Control flow

Learn:

-   `if`, `elif`, `else`
-   `for` and `while` loops
-   `break`, `continue` and `pass`
-   Nested conditions and loops
-   Truthy and falsy values
-   Writing conditions that are easy to read

## 0.3 Data structures

Understand when and why to use:

-   Lists
-   Tuples
-   Dictionaries
-   Sets
-   Strings and common string operations

Practice iterating, searching, sorting, adding, removing and updating
data. Learn how to choose a structure based on the problem rather than
memorising methods.

## 0.4 Functions and modular code

Learn:

-   Defining and calling functions
-   Parameters, arguments and return values
-   Default and keyword arguments
-   Scope and local variables
-   Breaking a large problem into smaller functions
-   Imports, modules and packages
-   Virtual environments and `pip`
-   Basic dependency management

## 0.5 Errors, files and debugging

Learn:

-   `try`, `except`, `else` and `finally`
-   Raising exceptions
-   Reading tracebacks
-   Reading and writing text and JSON files
-   Debugging with print statements and a debugger
-   Basic logging
-   Why catching every exception and ignoring it is dangerous

## 0.6 Object-oriented programming

Learn the practical meaning of:

-   Classes and objects
-   Attributes and methods
-   Constructors
-   Instance versus class attributes
-   Encapsulation
-   Inheritance and composition
-   Polymorphism
-   When a simple function is better than a class

Do not force OOP into every problem. Use it when it makes the code
easier to organise.

## 0.7 Basic problem-solving

Practice:

-   Searching and counting
-   Finding minimum and maximum values
-   Removing duplicates
-   Frequency maps using dictionaries
-   Sorting records
-   Working with nested data
-   Simple recursion
-   Basic time and space complexity

You do not need competitive-programming mastery to build web
applications. You do need to reason about data and write correct code.

### Phase 0 projects

Build these without following a full tutorial:

1.  **CLI expense tracker:** Add, list, edit and delete expenses.
    Persist them in a JSON file.
2.  **Contact book:** Search contacts, validate input and store records.
3.  **File analyser:** Read a text file and report word counts, frequent
    words and basic statistics.

### Exit checkpoint

You can write a small Python program from a blank file, split it into
functions, use appropriate data structures, handle invalid input, debug
errors and explain what your code does.

------------------------------------------------------------------------

# Phase 1 --- Developer tools and the web

**Suggested duration: 2--3 weeks**

Before building websites, understand the environment in which web
applications run.

## 1.1 Your development environment

Learn to use:

-   VS Code or another code editor effectively
-   Terminal / command prompt
-   Files, folders and paths
-   Environment variables
-   Installing and managing packages
-   Browser developer tools
-   Reading terminal output and application logs

Learn the basic commands for your operating system. If you use Windows,
become comfortable with PowerShell. Later, learn common Linux commands
too.

## 1.2 Git and GitHub

Learn:

-   What version control solves
-   Repository, working tree and staging area
-   `git init`, `git status`, `git add`, `git commit`
-   `git log`, `git diff`
-   Branches and merging
-   Remote repositories
-   `git clone`, `git pull`, `git push`
-   Pull requests and code review
-   Resolving merge conflicts
-   `.gitignore`
-   Writing useful commit messages
-   Reverting a commit versus resetting history

Create a GitHub account and put every serious project in a repository.
Add a useful README to each.

## 1.3 How the web works

Understand the request-response model:

1.  A user enters a URL.
2.  DNS helps resolve the domain to an IP address.
3.  The browser establishes a connection to the server.
4.  HTTP requests and responses carry data.
5.  The server processes the request.
6.  The browser renders the response.

Learn:

-   Client and server
-   Browser and web server
-   IP addresses and ports
-   DNS and domain names
-   HTTP and HTTPS
-   Request methods: GET, POST, PUT, PATCH and DELETE
-   Status codes: 2xx, 3xx, 4xx and 5xx
-   Headers, body and query parameters
-   JSON
-   Cookies and sessions
-   Same-origin policy and CORS
-   What an API is

You should understand the difference between a website, a web
application, a backend service and an API.

### Phase 1 mini-project

Create a small Python HTTP server or a tiny API and inspect its requests
using browser developer tools or an API client.

### Exit checkpoint

You can use Git without fear, inspect an HTTP request, explain what DNS
does at a high level and distinguish frontend responsibilities from
backend responsibilities.

------------------------------------------------------------------------

# Phase 2 --- HTML: structure of the web

**Suggested duration: 1--2 weeks**

HTML describes the structure and meaning of a page. It is not a
programming language.

## Topics

-   HTML document structure
-   Elements, tags and attributes
-   Headings, paragraphs and links
-   Images and alternative text
-   Ordered and unordered lists
-   Tables and when not to use them for layout
-   Forms and form controls
-   Labels, input types and validation attributes
-   Buttons
-   Semantic elements: `header`, `nav`, `main`, `section`, `article`,
    `aside` and `footer`
-   Metadata, page title and favicon
-   Audio and video basics
-   Accessibility fundamentals
-   Proper heading hierarchy

## Practice

Build static pages:

1.  Personal profile page
2.  Product or service landing page
3.  Registration form
4.  Multi-section event information page

Do not worry about making them beautiful yet. Focus on correct structure
and meaningful HTML.

### Exit checkpoint

You can build a structured page, create a usable form and explain why
semantic HTML and accessible labels matter.

------------------------------------------------------------------------

# Phase 3 --- CSS: layout and visual design

**Suggested duration: 3--4 weeks**

CSS controls presentation. Learn the fundamentals before adopting a
component library.

## 3.1 CSS fundamentals

-   Selectors and specificity
-   Inheritance and the cascade
-   Box model
-   Width, height, margin, padding and border
-   `display`
-   Positioning
-   Units: `px`, `%`, `rem`, `em`, `vw` and `vh`
-   Typography and font loading
-   Colours, backgrounds, borders and shadows
-   Pseudo-classes and pseudo-elements
-   CSS variables
-   Overflow and stacking context

## 3.2 Layout

Learn these properly:

-   Normal document flow
-   Flexbox
-   CSS Grid
-   Alignment and spacing
-   Positioning elements
-   Responsive containers
-   Fixed and sticky elements
-   Multi-column layouts

## 3.3 Responsive design

Learn:

-   Mobile-first design
-   Media queries
-   Fluid widths
-   Responsive typography
-   Flexible images
-   Breakpoints
-   Navigation on small screens
-   Testing at different viewport sizes

## 3.4 Design judgement

Practise:

-   Visual hierarchy
-   Spacing consistency
-   Contrast and readability
-   Typography pairing
-   Alignment
-   Reusable design tokens
-   Designing empty, loading, success and error states

Do not rely on gradients, shadows, rounded cards or animations to make
an interface look polished. Good layout and typography do most of the
work.

## 3.5 Optional CSS tooling

After understanding CSS, learn one utility or component approach, such
as Tailwind CSS. Understand the CSS it generates; do not let the
framework replace your CSS knowledge.

### Phase 3 project

Build a responsive multi-page personal portfolio or event website using
only HTML and CSS. Test it on mobile, tablet and desktop.

### Exit checkpoint

You can recreate a reasonably complex layout from a visual reference,
make it responsive and diagnose common spacing and alignment problems.

------------------------------------------------------------------------

# Phase 4 --- JavaScript: make the web interactive

**Suggested duration: 4--6 weeks**

JavaScript is essential for modern frontend development. Learn it
properly before jumping into React.

## 4.1 Language fundamentals

-   `let`, `const` and scope
-   Primitive values and reference values
-   Strings, numbers, booleans, `null` and `undefined`
-   Operators and type coercion
-   Conditions and loops
-   Functions and arrow functions
-   Arrays and objects
-   Destructuring
-   Spread and rest syntax
-   Template literals
-   Optional chaining and nullish coalescing
-   Modules: `import` and `export`

## 4.2 Working with data

Learn common array methods:

-   `map`
-   `filter`
-   `find`
-   `some` and `every`
-   `reduce`
-   `sort`
-   `forEach`

Understand mutation versus creating a new array or object. Practise
transforming API-shaped JSON data.

## 4.3 The browser and DOM

Learn:

-   What the DOM is
-   Selecting elements
-   Updating text and attributes
-   Creating and removing elements
-   Event listeners
-   Event bubbling and delegation
-   Form events and validation
-   Browser storage: local storage and session storage
-   URL parameters and browser history basics

## 4.4 Asynchronous JavaScript

This is particularly important.

Learn:

-   Synchronous versus asynchronous execution
-   Call stack and event loop at a conceptual level
-   Callbacks
-   Promises
-   `async` and `await`
-   `try` / `catch`
-   Fetch API
-   Loading and error states
-   JSON parsing
-   Handling failed network requests

Understand that a request can fail, take time or return unexpected data.
Your UI must handle all three.

## 4.5 Browser APIs and practical concepts

-   `fetch`
-   Timers
-   Clipboard API
-   File input basics
-   FormData
-   URL and URLSearchParams
-   Basic accessibility when updating interactive content

## 4.6 JavaScript debugging

Use browser developer tools:

-   Console
-   Sources and breakpoints
-   Network tab
-   Elements inspector
-   Application / storage panel
-   Performance basics

### Phase 4 projects

1.  **Todo application:** CRUD, filters, persistent browser storage.
2.  **Weather dashboard:** Fetch data from an API, handle loading and
    errors.
3.  **Searchable directory:** Search, sort, filter and paginate a
    dataset.
4.  **Form workflow:** Validation, error messages and success state.

### Exit checkpoint

You can write JavaScript without a framework, manipulate the DOM, fetch
remote data, handle asynchronous errors and transform arrays of objects.

------------------------------------------------------------------------

# Phase 5 --- TypeScript

**Suggested duration: 1--2 weeks**

TypeScript adds a type system to JavaScript. It helps catch mistakes and
makes larger codebases easier to maintain.

## Topics

-   Basic types
-   Type inference
-   Arrays and objects
-   Type aliases and interfaces
-   Union and intersection types
-   Literal types
-   Optional properties
-   Function parameter and return types
-   Narrowing and type guards
-   Generics
-   Utility types: `Partial`, `Pick`, `Omit`, `Record` and `Readonly`
-   Typing API responses
-   `unknown` versus `any`
-   TypeScript configuration

Do not silence the compiler with `any` everywhere. Learn to model the
data accurately.

### Practice project

Convert one of your JavaScript projects to TypeScript. Type its data
models, functions, form values and API responses.

### Exit checkpoint

You can define types for application data, type component props and
understand common compiler errors.

------------------------------------------------------------------------

# Phase 6 --- React: build component-based interfaces

**Suggested duration: 4--5 weeks**

React helps you build interfaces from reusable components. Learn React
concepts before relying heavily on a framework built on top of it.

## 6.1 Core concepts

-   Components
-   JSX
-   Props
-   State
-   Event handling
-   Conditional rendering
-   Rendering lists and keys
-   Component composition
-   Controlled forms
-   Lifting state up
-   Sharing data between components

## 6.2 Hooks

Understand when and why to use:

-   `useState`
-   `useEffect`
-   `useRef`
-   `useMemo`
-   `useCallback`
-   `useContext`
-   Custom hooks

Pay special attention to `useEffect`: understand dependencies, cleanup
and why effects should not be used for every calculation.

## 6.3 Application structure

Learn:

-   Component boundaries
-   Reusable UI components
-   Separation of concerns
-   Organising files by feature or responsibility
-   Context for shared state
-   When local state is enough
-   Basic state-management trade-offs

You can learn a dedicated state library later if a real project needs
it. Do not add one just because a tutorial uses it.

## 6.4 Working with APIs

-   Fetching data
-   Loading and error states
-   Empty states
-   Submitting forms
-   Handling stale data
-   Avoiding unnecessary requests
-   Pagination and filtering
-   Keeping UI state consistent with server data

## 6.5 Routing

Learn client-side routing:

-   Routes and nested routes
-   Route parameters
-   Navigation
-   Not-found pages
-   Protected page concepts
-   Query parameters

## 6.6 UI quality

-   Accessible components
-   Keyboard navigation
-   Focus management
-   Responsive layouts
-   Reusable form controls
-   Component-level error handling
-   Avoiding unnecessary re-renders

### Phase 6 project

Build a dashboard with:

-   Login screen (the authentication can initially be mocked)
-   Navigation
-   List and detail views
-   Search and filters
-   Create/edit forms
-   Loading, empty and error states
-   Responsive layout

### Exit checkpoint

You can build a multi-page React interface, reason about state and
props, fetch data and structure components without putting the entire
application in one file.

------------------------------------------------------------------------

# Phase 7 --- Next.js: build production-oriented web applications

**Suggested duration: 3--4 weeks**

Next.js builds on React and provides routing, rendering and
application-level features. Learn it after React, not instead of React.

## Topics

-   App Router
-   Pages and layouts
-   File-based routing
-   Dynamic routes
-   Loading and error UI
-   Not-found handling
-   Server Components and Client Components
-   When to use `"use client"`
-   Server-side rendering and static generation concepts
-   Data fetching
-   Route handlers
-   Metadata and SEO
-   Image and font optimisation
-   Environment variables
-   Deployment basics

Understand the difference between code that runs in the browser and code
that runs on the server. Never expose a secret through a public
environment variable.

## Styling and UI systems

Choose a consistent approach:

-   CSS Modules, plain CSS or Tailwind CSS
-   A component library when it genuinely speeds up development
-   Your own design tokens for colours, spacing, typography and layout

Learn to customise components rather than accepting default styling
blindly.

## Performance fundamentals

-   Avoid shipping unnecessary JavaScript
-   Optimise images and fonts
-   Understand client/server boundaries
-   Avoid unnecessary client-side fetching
-   Use pagination for large datasets
-   Measure before optimising

### Phase 7 project

Build a production-style frontend for a real use case, such as:

-   Event discovery and registration
-   A small SaaS dashboard
-   A learning management portal
-   A booking interface

It should have multiple routes, reusable components, responsive
behaviour, metadata and real API integration once the backend phase is
complete.

### Exit checkpoint

You can build and deploy a multi-route Next.js application and explain
what runs on the server versus the client.

------------------------------------------------------------------------

# Phase 8 --- Backend engineering with Python and FastAPI

**Suggested duration: 4--6 weeks**

Now return to Python with a real application-engineering purpose. Your
backend receives requests, validates data, applies business rules,
accesses storage and returns responses.

## 8.1 Backend foundations

Understand:

-   API server
-   Request lifecycle
-   Routing
-   HTTP methods and status codes
-   Request body, path parameters and query parameters
-   Headers
-   JSON serialisation
-   Validation
-   Error responses
-   Middleware
-   Dependency injection
-   Configuration and environment variables

## 8.2 FastAPI fundamentals

Learn:

-   Creating an application
-   Defining routes
-   Path and query parameters
-   Pydantic request and response models
-   Validation and serialisation
-   Response models
-   HTTP exceptions
-   Dependency injection
-   Middleware
-   CORS configuration
-   Routers and modular application structure
-   Automatic OpenAPI documentation
-   Async endpoints and when asynchronous code is useful

Understand the difference between `def` and `async def`. Do not assume
that adding `async` automatically makes every operation faster.

## 8.3 Design good APIs

Learn to:

-   Name resources consistently
-   Choose appropriate HTTP methods
-   Return meaningful status codes
-   Validate input at the boundary
-   Keep response formats consistent
-   Design pagination, filtering and sorting
-   Handle missing resources
-   Avoid leaking internal exception details
-   Version APIs when necessary
-   Document endpoints

## 8.4 Backend code organisation

A maintainable service commonly separates:

-   API routes
-   Schemas
-   Business logic / services
-   Database access
-   Configuration
-   Authentication and authorisation
-   Shared utilities

Do not create dozens of abstract layers for a tiny application.
Introduce structure when it makes responsibilities clearer.

## 8.5 Async and background work

Learn:

-   Blocking versus non-blocking I/O
-   Async database and HTTP clients
-   Background tasks
-   Long-running work
-   Job queues at a conceptual level
-   Retry and failure handling

Use background workers for work that should not hold a user's HTTP
request open. Learn a queue system only after understanding the problem
it solves.

### Phase 8 project

Build a **task management API** with:

-   User registration and login
-   CRUD for tasks
-   Ownership rules
-   Validation
-   Filtering and pagination
-   Consistent errors
-   API documentation
-   Tests for core endpoints

Initially, use an in-memory store or simple local persistence only to
learn the API layer. Replace it with a proper database in the next
phase.

### Exit checkpoint

You can design and implement a documented REST API, validate incoming
data, separate business logic from routes and explain the request
lifecycle.

------------------------------------------------------------------------

# Phase 9 --- Databases and data modelling

**Suggested duration: 4--5 weeks**

A database is not just somewhere to save JSON. Good data modelling is a
core engineering skill.

## 9.1 SQL and relational databases

Start with PostgreSQL and learn:

-   Database, schema, table and row
-   Data types
-   Primary keys
-   Foreign keys
-   Unique and not-null constraints
-   `SELECT`, `INSERT`, `UPDATE`, `DELETE`
-   `WHERE`, `ORDER BY`, `LIMIT`
-   Joins
-   Aggregations and `GROUP BY`
-   Subqueries
-   Indexes
-   Constraints
-   Relationships: one-to-one, one-to-many and many-to-many
-   Normalisation basics

Write SQL manually. Do not rely on an ORM to hide the database from you.

## 9.2 Transactions and correctness

Understand:

-   What a transaction is
-   Commit and rollback
-   Atomicity and consistency
-   Isolation at a practical level
-   Race conditions
-   Unique constraints as protection against duplicate data
-   Why a sequence of separate queries can fail halfway through

## 9.3 Database performance

Learn:

-   What an index does
-   When indexes help and when they hurt
-   Query plans at a basic level
-   Avoiding N+1 query patterns
-   Pagination strategies
-   Connection pooling
-   Backups and restore basics

## 9.4 Python database integration

Learn one approach well:

-   SQLAlchemy 2.x or another established Python ORM
-   Database models
-   Relationships
-   Queries
-   Sessions
-   Transactions
-   Migrations using Alembic
-   Managing connections safely

Understand what SQL the ORM generates. Know when raw SQL is appropriate.

## 9.5 NoSQL concepts

After relational databases, understand document databases such as
MongoDB:

-   Documents and collections
-   Flexible document structures
-   Embedding versus referencing
-   Indexes
-   Query patterns
-   Aggregation basics
-   When a document database is a good fit

Do not choose NoSQL simply because the data is JSON. Relational
databases can store and query JSON too.

## 9.6 Redis and caching

Learn Redis for:

-   Key-value storage
-   Caching
-   Expiration / TTL
-   Counters
-   Rate-limiting concepts
-   Temporary state
-   Basic queue and coordination concepts

Understand cache invalidation and stale data. Redis should not
automatically become the source of truth for important business records.

### Phase 9 project

Upgrade your task management API:

-   Use PostgreSQL
-   Create a relational schema
-   Add migrations
-   Enforce ownership through database queries
-   Add pagination and indexes where appropriate
-   Use transactions for multi-step operations
-   Add Redis caching only for a clear use case

### Exit checkpoint

You can model a relational database, write SQL, use migrations and
transactions, and explain why you chose a particular data store.

------------------------------------------------------------------------

# Phase 10 --- Authentication, authorisation and security

**Suggested duration: 3--4 weeks**

Security is not a final feature to add before launch. It affects your
data model, API design and frontend from the beginning.

## 10.1 Authentication

Understand:

-   Authentication versus authorisation
-   Password hashing versus encryption
-   Salting and secure password hashing
-   Registration and login flows
-   Sessions and cookies
-   Access tokens and refresh tokens
-   JWT structure and limitations
-   Token expiry and rotation
-   Logout and revocation trade-offs
-   Email verification and password reset flows

Use established, maintained libraries. Never invent your own
password-hashing or cryptography system.

## 10.2 Authorisation

Learn:

-   User identity
-   Roles and permissions
-   Role-based access control (RBAC)
-   Resource ownership
-   Permission checks on the backend
-   Least privilege
-   Admin and staff access boundaries

A hidden frontend button is not an authorisation system. Every protected
operation must be checked by the backend.

## 10.3 Web security

Understand and defend against:

-   SQL injection
-   Cross-site scripting (XSS)
-   Cross-site request forgery (CSRF)
-   Broken access control / IDOR
-   Insecure file uploads
-   Brute-force login attempts
-   Weak secrets
-   Overly permissive CORS
-   Sensitive data in logs
-   Missing rate limits
-   Unsafe dependency versions

Also learn secure cookie settings, HTTPS, input validation, output
encoding and safe error messages.

### Phase 10 project

Add to your application:

-   Secure registration and login
-   Password hashing
-   Protected routes
-   Role and ownership checks
-   Token or session lifecycle
-   Rate limiting for sensitive endpoints
-   Password reset or email verification flow
-   Security-focused tests

### Exit checkpoint

You can explain how a login works end to end and demonstrate that users
cannot access another user's data by changing an ID in a request.

------------------------------------------------------------------------

# Phase 11 --- Connect real services

**Suggested duration: 2--4 weeks**

Real applications rarely operate in isolation.

Learn how to integrate:

## Email

-   Transactional email
-   Verification and password-reset messages
-   Templates
-   Delivery failures
-   Retry behaviour
-   Sender-domain configuration and email authentication basics

## File uploads and object storage

-   Multipart uploads
-   File size and type validation
-   Safe file naming
-   Object storage concepts
-   Public versus private files
-   Signed URLs
-   Access control
-   Image processing basics

## Payments

-   Payment lifecycle
-   Orders and payment records
-   Server-side amount verification
-   Webhooks
-   Signature verification
-   Idempotency
-   Duplicate webhook delivery
-   Refund and failure states

Never trust the frontend to tell your backend that a payment succeeded.
Verify payment events on the server.

## Third-party APIs

-   API keys
-   OAuth concepts
-   Timeouts
-   Retries with limits
-   Rate limits
-   Error handling
-   External service outages
-   Data validation

### Phase 11 project

Extend your application with at least two real integrations, such as
transactional email and file uploads. Add payments only if the product
genuinely needs them.

### Exit checkpoint

You can integrate an external service without exposing credentials,
trusting unverified client data or assuming every request succeeds.

------------------------------------------------------------------------

# Phase 12 --- Testing and code quality

**Suggested duration: 2--3 weeks, then ongoing**

Tests are how you make changes without constantly breaking existing
behaviour.

## Backend testing

Learn:

-   Unit tests
-   Integration tests
-   API tests
-   pytest
-   Fixtures
-   Test database setup
-   Mocking external services
-   Testing validation and error cases
-   Testing permissions and ownership
-   Testing transaction-sensitive behaviour

## Frontend testing

Learn:

-   Component tests
-   User interaction tests
-   Form validation tests
-   Mocking API responses
-   Browser-level end-to-end testing
-   Testing loading, empty and error states

## Engineering quality

Learn:

-   Formatting and linting
-   Type checking
-   Consistent naming
-   Small, understandable functions
-   Avoiding duplicated logic
-   Useful logging
-   Code review
-   Writing clear README and API documentation

Do not chase a 100% coverage number. Prioritise important business
rules, security boundaries and failure cases.

### Exit checkpoint

You can make a change, run a test suite and gain reasonable confidence
that important existing behaviour still works.

------------------------------------------------------------------------

# Phase 13 --- Docker, Linux and deployment

**Suggested duration: 3--4 weeks**

A developer should know how their application gets from a laptop to a
running server.

## 13.1 Linux and server basics

Learn:

-   Filesystem and permissions
-   Users and groups
-   Processes
-   Ports
-   Environment variables
-   SSH
-   Logs
-   Services and process management
-   Disk and memory usage
-   Basic networking tools
-   Firewall basics

## 13.2 Docker

Learn:

-   Why containers exist
-   Images and containers
-   Dockerfile
-   Build context
-   Ports
-   Volumes
-   Environment variables
-   Docker Compose
-   Container networking
-   Logs and health checks
-   Multi-stage builds
-   Image size and security basics

Containerise your backend and run it locally with PostgreSQL and Redis
using Docker Compose.

## 13.3 Deploy the application

Understand the pieces:

-   Frontend hosting
-   Backend hosting
-   Database hosting
-   Environment configuration
-   Domain and DNS
-   HTTPS certificates
-   Reverse proxy
-   Static assets
-   File storage
-   Database migrations
-   Process restarts
-   Backups

Deploy a simple version first. Managed platforms are perfectly fine for
learning. Later, deploy to a VPS to understand more of the
infrastructure yourself.

## 13.4 Production configuration

Learn to:

-   Keep secrets outside Git
-   Separate development and production settings
-   Configure allowed origins
-   Run migrations safely
-   Set resource limits
-   Configure health endpoints
-   Handle graceful shutdown
-   Back up data and test restoration
-   Roll back a bad release

### Phase 13 project

Deploy your full-stack application with:

-   A public frontend
-   A separate API service
-   A production database
-   HTTPS and a custom domain
-   Environment variables
-   Logs and a health endpoint
-   A documented deployment process

### Exit checkpoint

You can deploy an application, inspect logs, diagnose a failed service,
update environment configuration and explain how traffic reaches your
backend.

------------------------------------------------------------------------

# Phase 14 --- Cloud and production engineering

**Suggested duration: 4--6 weeks for fundamentals; continue learning in
real projects**

You do not need to become a cloud architect to be a full-stack
developer. You should understand enough infrastructure to operate the
applications you build.

Choose one cloud provider first. For this roadmap, AWS is a useful
option.

## AWS fundamentals

Learn the purpose of:

-   IAM users, roles and policies
-   Regions and Availability Zones
-   VPC concepts
-   Security groups
-   EC2
-   S3
-   CloudFront
-   Route 53
-   RDS
-   CloudWatch
-   Secrets Manager or Parameter Store
-   Load balancers
-   Container hosting concepts

Understand permissions and networking before trying to assemble a
complex architecture.

## CI/CD

Learn:

-   What continuous integration and deployment mean
-   Automated tests on every change
-   Build pipelines
-   Environment-specific configuration
-   Deployment approvals
-   Rollbacks
-   GitHub Actions or an equivalent CI tool

## Observability and reliability

Learn the difference between:

-   Logs: what happened
-   Metrics: how the system is behaving over time
-   Traces: how a request moves through services

Understand:

-   Health checks
-   Error rates
-   Latency
-   Traffic
-   Resource utilisation
-   Alerts
-   Incident investigation
-   Backups and recovery
-   Availability and graceful degradation

## Networking fundamentals

Learn:

-   TCP/IP concepts
-   Ports
-   HTTP and TLS
-   DNS records
-   Reverse proxies
-   Load balancing
-   Private and public networks
-   Firewalls
-   NAT at a conceptual level

### Phase 14 project

Create a repeatable deployment pipeline for your application. Every pull
request should run checks; a successful merge should be deployable
through a documented process.

### Exit checkpoint

You can describe the infrastructure behind your deployed application,
identify where to look when it fails and make a safe, repeatable
deployment.

------------------------------------------------------------------------

# Phase 15 --- Build one serious end-to-end product

**Suggested duration: 6--10 weeks**

This is the most important phase. Tutorials introduce concepts; a
complete product teaches you how the pieces interact.

Pick a problem that has real users or a realistic workflow. Avoid
building another generic calculator or static portfolio.

## Suggested capstone: Event management platform

This is one example, not a required project. You can use the same scope
for a booking system, learning platform, inventory tool or SaaS product.

### User-facing features

-   Landing page
-   Account registration and login
-   User profile
-   Browse and search events
-   Event details
-   Registration
-   Ticket or booking history
-   Confirmation email
-   QR code or booking reference
-   Responsive design
-   Useful empty, loading and error states

### Admin features

-   Admin login and permissions
-   Create and edit events
-   Manage capacity
-   View registrations
-   Search attendees
-   Check-in workflow
-   Basic analytics
-   Export data

### Backend requirements

-   REST API
-   Pydantic validation
-   PostgreSQL schema
-   Migrations
-   Authentication and authorisation
-   Ownership and role checks
-   Pagination and filtering
-   Email integration
-   Payment integration if needed
-   Webhook verification if payments are used
-   Rate limiting
-   Structured logs
-   Tests

### Production requirements

-   Deployed frontend and API
-   Custom domain and HTTPS
-   Managed or backed-up database
-   Environment separation
-   CI checks
-   Health endpoint
-   Monitoring and error tracking
-   Backup and restore plan
-   Clear README and API documentation

### Build it in milestones

1.  Write a one-page product brief. Define the user, problem and scope.
2.  Sketch the key screens and user journeys.
3.  Design the database before writing every endpoint.
4.  Create the API contract and implement the backend foundation.
5.  Build the frontend around real API responses.
6.  Add authentication and permission checks.
7.  Add integrations and failure handling.
8.  Write tests for critical flows.
9.  Deploy a usable version.
10. Ask people to use it, collect feedback and fix real problems.
11. Document architecture, setup, deployment and trade-offs.
12. Improve one meaningful part based on actual usage.

Do not build every feature at once. Get one complete user journey
working, then expand.

### Exit checkpoint

A person other than you can use the deployed application. You can
explain its architecture, data model, security decisions, deployment and
known limitations.

------------------------------------------------------------------------

# Phase 16 --- Computer science and interview readiness

**Ongoing; study alongside projects**

You do not need to pause web development for six months to study
computer science. Build this knowledge steadily.

## Data structures and algorithms

Prioritise:

-   Arrays and strings
-   Hash maps and sets
-   Two pointers
-   Sliding window
-   Stacks and queues
-   Linked lists
-   Binary search
-   Sorting
-   Trees and binary search trees
-   Heaps
-   Graph traversal: BFS and DFS
-   Recursion and backtracking
-   Basic dynamic programming

For each topic:

1.  Understand the data structure or pattern.
2.  Solve a few easy problems.
3.  Solve medium problems.
4.  Explain time and space complexity.
5.  Revisit problems you could not solve independently.

## Core CS subjects

Learn practical fundamentals of:

-   Operating systems: processes, threads, memory and concurrency
-   Networking: DNS, TCP, HTTP, TLS and sockets
-   Databases: indexes, transactions, isolation and query performance
-   OOP and basic design principles
-   Concurrency and asynchronous execution
-   Basic system design: APIs, caching, queues, databases and scaling

## Interview preparation

Be ready to:

-   Explain projects and trade-offs
-   Write code without relying on autocomplete
-   Debug unfamiliar code
-   Explain HTTP and REST
-   Design a small database schema
-   Explain authentication and authorisation
-   Discuss deployment and production failures
-   Explain a feature from browser click to database query and back

Your projects should give you concrete stories to discuss. Do not
memorise definitions without understanding how they apply.

------------------------------------------------------------------------

# 3. Suggested timeline

The following is an approximate schedule for someone studying around
16--22 focused hours per week. It is not a guarantee or a deadline.

  -----------------------------------------------------------------------
  Month                   Main focus              Expected outcome
  ----------------------- ----------------------- -----------------------
  1                       Python foundations,     Small Python programs
                          terminal, Git, web      and confidence with
                          basics                  tools

  2                       HTML and CSS            Responsive static
                                                  websites

  3                       JavaScript              Interactive browser
                                                  applications

  4                       Advanced JavaScript and Typed, API-driven
                          TypeScript              frontend features

  5                       React                   Multi-page
                                                  component-based
                                                  application

  6                       Next.js                 Deployed frontend

  7                       FastAPI and REST APIs   Working backend service

  8                       PostgreSQL, SQL and ORM Persistent application
                                                  data

  9                       Authentication,         Full-stack application
                          security and            with real user flows
                          integrations            

  10                      Testing, Docker and     Tested and deployed
                          deployment              application

  11                      Cloud, CI/CD and        Repeatable production
                          observability           workflow

  12                      Capstone, revision and  Portfolio-ready
                          interview preparation   end-to-end product
  -----------------------------------------------------------------------

Some learners will need longer, especially if they are studying
alongside college or a job. That is normal. Do not rush through a phase
to match the calendar.

------------------------------------------------------------------------

# 4. Portfolio: what to build and in what order

A strong portfolio is not a collection of 15 tutorial clones. Aim for a
small number of projects that demonstrate increasing engineering
ability.

  -----------------------------------------------------------------------
  Project                             Skills demonstrated
  ----------------------------------- -----------------------------------
  Python CLI expense tracker          Programming, functions, data
                                      structures, file handling

  Responsive portfolio / landing page HTML, CSS, responsive design

  JavaScript dashboard                DOM, events, async requests, API
                                      integration

  React task dashboard                Components, state, forms, routing

  FastAPI task API                    REST, validation, backend structure

  Database-backed application         SQL, relationships, migrations,
                                      transactions

  Full-stack capstone                 Frontend, backend, auth,
                                      integrations, tests and deployment
  -----------------------------------------------------------------------

For every serious project, include:

-   A clear README
-   Problem statement and feature list
-   Technology choices and why you chose them
-   Setup instructions
-   Environment variable example file without real secrets
-   Screenshots or a short demo
-   Architecture overview
-   API documentation where relevant
-   Tests and how to run them
-   Live deployment if practical
-   Known limitations and future improvements

A deployed, well-documented application with thoughtful engineering is
more valuable than many unfinished repositories.

------------------------------------------------------------------------

# 5. How to learn effectively

## Use documentation as a normal part of development

Useful official resources:

  Topic            Resource
  ---------------- ---------------------------------------------------------
  Python           https://docs.python.org/3/tutorial/
  Git              https://git-scm.com/doc
  HTML             https://developer.mozilla.org/en-US/docs/Web/HTML
  CSS              https://developer.mozilla.org/en-US/docs/Web/CSS
  JavaScript       https://developer.mozilla.org/en-US/docs/Web/JavaScript
  TypeScript       https://www.typescriptlang.org/docs/
  React            https://react.dev/learn
  Next.js          https://nextjs.org/docs
  FastAPI          https://fastapi.tiangolo.com/
  Pydantic         https://docs.pydantic.dev/
  PostgreSQL       https://www.postgresql.org/docs/
  SQLAlchemy       https://docs.sqlalchemy.org/
  Redis            https://redis.io/docs/
  MongoDB          https://www.mongodb.com/docs/
  Docker           https://docs.docker.com/
  GitHub Actions   https://docs.github.com/en/actions
  AWS              https://docs.aws.amazon.com/

Documentation is a reference, not always the easiest first explanation.
It is fine to learn a concept from a course or tutorial and then use the
official docs to verify how it actually works.

## A practical approach to tutorials

For each tutorial:

1.  Watch or read a small section.
2.  Close the tutorial.
3.  Rebuild the feature from memory.
4.  Change the requirements.
5.  Debug the problems yourself.
6.  Commit the result.
7.  Write down what you learned.

If you cannot build a slightly modified version without the tutorial,
you have not learned the concept well enough yet.

## Use AI as a learning assistant, not as a replacement for learning

Good uses:

-   Ask for a concept to be explained at your current level.
-   Ask for hints before asking for a complete solution.
-   Ask it to review code you wrote.
-   Ask it to generate edge cases for your tests.
-   Ask it to explain an error message.
-   Ask it to compare two approaches and their trade-offs.

Bad habits:

-   Generating an entire project before understanding the requirements
-   Accepting code you cannot explain
-   Asking AI to fix an error without reading the traceback
-   Treating generated code as secure or production-ready by default

A useful test: if you cannot explain a function, modify it safely or
write a test for it, you should not consider that part finished.

------------------------------------------------------------------------

# 6. What not to learn too early

These technologies can be useful, but they are not prerequisites for
becoming a full-stack developer.

  -----------------------------------------------------------------------
  Technology / topic                  When to learn it
  ----------------------------------- -----------------------------------
  Kubernetes                          After you understand Docker,
                                      networking and deployment

  Microservices                       After you have built and operated a
                                      well-structured monolith

  Kafka                               When you have a real
                                      event-streaming problem

  GraphQL                             When its query model benefits your
                                      product

  Multiple frontend frameworks        After you are productive with one

  Multiple backend languages          When a project or role calls for
                                      them

  Complex state-management libraries  When local state and simpler
                                      patterns are no longer enough

  Advanced system design              After you understand how ordinary
                                      applications work

  Infrastructure as Code              After you understand the
                                      infrastructure you are describing
  -----------------------------------------------------------------------

The objective is not to collect technology names. It is to solve
problems with the simplest design that meets the requirements.

------------------------------------------------------------------------

# 7. Final competency checklist

Use this as a self-assessment. Be honest: "I watched a video about it"
does not count as "I can do it".

## Programming and tools

-   [ ] I can write and debug Python programs independently.
-   [ ] I understand functions, data structures, modules and OOP
    fundamentals.
-   [ ] I can use a terminal and manage project dependencies.
-   [ ] I can use Git branches, commits, remotes and pull requests.

## Web and frontend

-   [ ] I understand HTTP, DNS, requests, responses and APIs.
-   [ ] I can write semantic HTML.
-   [ ] I can build responsive layouts with CSS.
-   [ ] I can write modern JavaScript without a framework.
-   [ ] I understand promises, async/await and Fetch.
-   [ ] I can use TypeScript to model application data.
-   [ ] I can build React components and manage state.
-   [ ] I can build and deploy a Next.js application.
-   [ ] I can create accessible loading, empty, error and success
    states.

## Backend and data

-   [ ] I can design and document a REST API.
-   [ ] I can build a FastAPI application.
-   [ ] I can validate requests and return consistent errors.
-   [ ] I can write SQL and model relational data.
-   [ ] I understand indexes, transactions and migrations.
-   [ ] I can integrate a database with Python.
-   [ ] I understand when Redis or a document database is useful.

## Security and integrations

-   [ ] I understand authentication and authorisation.
-   [ ] I can implement password hashing and protected endpoints using
    established libraries.
-   [ ] I enforce permissions on the backend.
-   [ ] I know common web security risks.
-   [ ] I can integrate external APIs and handle failures.
-   [ ] I understand webhook verification and idempotency.

## Testing and production

-   [ ] I can write backend and frontend tests.
-   [ ] I can use Docker and Docker Compose.
-   [ ] I can deploy a frontend, backend and database.
-   [ ] I can configure domains, HTTPS and environment variables.
-   [ ] I can inspect logs and troubleshoot a failing service.
-   [ ] I understand backups, health checks and basic monitoring.
-   [ ] I can explain my application's architecture and trade-offs.

You are ready to present yourself as a capable junior full-stack
developer when you can demonstrate these skills through a working
application---not merely when you finish the last chapter.

------------------------------------------------------------------------

# 8. The standard to aim for

By the end of this roadmap, you should be able to receive a problem
statement such as:

> "Build a platform where users can register, browse available events,
> book a ticket, receive confirmation and let organisers manage
> attendance."

...and independently work through:

1.  Clarifying requirements and user journeys
2.  Designing the interface
3.  Modelling users, events, bookings and permissions
4.  Defining API contracts
5.  Building the frontend
6.  Implementing backend business logic
7.  Persisting data safely
8.  Integrating email or payments
9.  Testing critical paths and failure cases
10. Deploying the application
11. Monitoring it and fixing production issues
12. Explaining the decisions and trade-offs

That is the real destination: **not knowing a particular framework, but
being able to turn an idea into a working, maintainable web product.**

Keep building. Finish things. Deploy them. Learn from what breaks.
Repeat.
