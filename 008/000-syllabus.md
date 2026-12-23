
```text
🟧 GROUP 08 — NETWORKING WITH C# AND .NET
│
├── 32. NETWORK FUNDAMENTALS
│   │
│   ├── 32.01 NETWORKING SETUP IN C#
│   │   ├── Import System.Net, System.Net.Http, System.Net.Sockets
│   │   ├── Create .NET Console Networking Projects with dotnet new
│   │   ├── Create Separate Client and Server Applications
│   │   ├── Configure Hostname, IP Address, and Port
│   │   ├── Run Client and Server on localhost
│   │   ├── Use async, await, Task, and CancellationToken
│   │   ├── Handle Network Exceptions with try/catch
│   │   └── Dispose Connections with using and await using
│   │
│   ├── 32.02 IP ADDRESS PROGRAMMING
│   │   ├── Create IPAddress Objects
│   │   ├── Parse IP Addresses with IPAddress.Parse()
│   │   ├── Validate Addresses with IPAddress.TryParse()
│   │   ├── Use IPAddress.Loopback and IPv6Loopback
│   │   ├── Use IPAddress.Any and IPv6Any
│   │   ├── Create IPEndPoint Objects
│   │   ├── Read AddressFamily and Address Bytes
│   │   ├── Detect Loopback Addresses
│   │   ├── Parse CIDR Networks with IPNetwork.TryParse()
│   │   └── Check IP Address Membership with IPNetwork.Contains()
│   │
│   ├── 32.03 HOSTNAME AND DNS PROGRAMMING
│   │   ├── Read Local Hostname with Dns.GetHostName()
│   │   ├── Resolve Hostnames with Dns.GetHostAddressesAsync()
│   │   ├── Read Host Information with Dns.GetHostEntryAsync()
│   │   ├── Resolve IPv4 and IPv6 Addresses
│   │   ├── Iterate through DNS Results
│   │   ├── Handle DNS Resolution Failures
│   │   ├── Use CancellationToken with Supported DNS APIs
│   │   └── Build a DNS Lookup Console Application
│   │
│   ├── 32.04 NETWORK INTERFACE PROGRAMMING
│   │   ├── Use NetworkInterface.GetAllNetworkInterfaces()
│   │   ├── Read Interface Name, ID, and Description
│   │   ├── Check OperationalStatus
│   │   ├── Read NetworkInterfaceType
│   │   ├── Read IPv4 and IPv6 Addresses
│   │   ├── Read Gateway Addresses
│   │   ├── Read Configured DNS Servers
│   │   ├── Inspect DHCP Properties Where Supported
│   │   └── Build a Local Network Information Tool
│   │
│   ├── 32.05 TCP AND UDP DATA HANDLING
│   │   ├── Convert Strings to Bytes with Encoding.UTF8.GetBytes()
│   │   ├── Convert Bytes to Strings with Encoding.UTF8.GetString()
│   │   ├── Define Request and Response Message Models
│   │   ├── Understand TCP Stream Reads in Code
│   │   ├── Handle Partial TCP Messages
│   │   ├── Understand UDP Datagram Boundaries
│   │   ├── Detect Missing or Duplicate Application Messages
│   │   └── Implement Simple Request/Acknowledgment Messages
│   │
│   ├── 32.06 HTTP AND HTTPS PROGRAMMING BASICS
│   │   ├── Create Uri Objects
│   │   ├── Validate URLs with Uri.TryCreate()
│   │   ├── Build URLs with UriBuilder
│   │   ├── Encode Query Values with Uri.EscapeDataString()
│   │   ├── Use HttpMethod.Get, Post, Put, Patch, and Delete
│   │   ├── Read HttpStatusCode Values
│   │   ├── Set Accept and Content-Type Headers
│   │   ├── Distinguish HTTP Errors from Connection Failures
│   │   └── Build a Simple HTTP Status Checker
│   │
│   ├── 32.07 NETWORK CONFIGURATION AND ENDPOINTS
│   │   ├── Read Server Host and Port from appsettings.json
│   │   ├── Read Network Settings from Environment Variables
│   │   ├── Validate Hostnames and Port Ranges
│   │   ├── Configure Localhost and Remote Endpoints
│   │   ├── Select IPv4 or IPv6 Endpoints
│   │   ├── Configure Outgoing Proxy Addresses
│   │   ├── Handle Reverse Proxy and Load Balancer URLs
│   │   └── Avoid Hardcoded Network Configuration
│   │
│   └── 32.08 NETWORK TIMING AND BASIC DIAGNOSTICS
│       ├── Measure Operations with Stopwatch
│       ├── Calculate Bytes Transferred
│       ├── Calculate Approximate Transfer Speed
│       ├── Measure Request Duration
│       ├── Compare Sequential and Concurrent Requests
│       ├── Set Timeouts and Cancellation Deadlines
│       ├── Log Successful and Failed Network Operations
│       └── Build a Network Connectivity Test Utility
│
├── 33. SOCKET PROGRAMMING
│   │
│   ├── 33.01 SOCKET CLASS FUNDAMENTALS
│   │   ├── Create Socket Objects
│   │   ├── Use AddressFamily.InterNetwork and InterNetworkV6
│   │   ├── Use SocketType.Stream and SocketType.Dgram
│   │   ├── Use ProtocolType.Tcp and ProtocolType.Udp
│   │   ├── Bind Sockets with Bind()
│   │   ├── Start Listening with Listen()
│   │   ├── Accept Connections with AcceptAsync()
│   │   ├── Connect with ConnectAsync()
│   │   ├── Send Data with SendAsync()
│   │   ├── Receive Data with ReceiveAsync()
│   │   ├── Handle Partial Sends and Receives
│   │   ├── Read LocalEndPoint and RemoteEndPoint
│   │   └── Shut Down and Dispose Socket Connections
│   │
│   ├── 33.02 TCPCLIENT PROGRAMMING
│   │   ├── Create TcpClient Objects
│   │   ├── Connect to Server with ConnectAsync()
│   │   ├── Obtain NetworkStream with GetStream()
│   │   ├── Write Bytes with WriteAsync()
│   │   ├── Read Bytes with ReadAsync()
│   │   ├── Send UTF-8 Text Messages
│   │   ├── Read Server Responses
│   │   ├── Handle Remote Connection Closure
│   │   ├── Implement Send and Receive Loops
│   │   ├── Protect Concurrent Writes
│   │   ├── Handle Connection Timeouts
│   │   └── Build a TCP Client Console Application
│   │
│   ├── 33.03 TCPLISTENER SERVER PROGRAMMING
│   │   ├── Create TcpListener Objects
│   │   ├── Bind Server to IPAddress and Port
│   │   ├── Start Server with Start()
│   │   ├── Accept Clients with AcceptTcpClientAsync()
│   │   ├── Obtain Client NetworkStream
│   │   ├── Read Incoming Client Messages
│   │   ├── Send Responses to Clients
│   │   ├── Implement a TCP Echo Server
│   │   ├── Handle Multiple Clients with Async Methods
│   │   ├── Track Connected Clients
│   │   ├── Limit Concurrent Connections
│   │   ├── Handle Client Disconnections
│   │   └── Stop the Server Gracefully
│   │
│   ├── 33.04 NETWORKSTREAM PROGRAMMING
│   │   ├── Read and Write byte[] Buffers
│   │   ├── Use Memory<byte> with Async Stream APIs
│   │   ├── Handle ReadAsync() Returning Zero
│   │   ├── Read Fixed-Length Messages with ReadExactlyAsync()
│   │   ├── Implement Newline-Delimited Messages
│   │   ├── Implement Length-Prefixed Messages
│   │   ├── Use BinaryPrimitives for Message Lengths
│   │   ├── Validate Message Length before Allocation
│   │   ├── Decode UTF-8 across Buffer Boundaries
│   │   ├── Send JSON Messages over TCP
│   │   └── Receive and Deserialize Framed JSON Messages
│   │
│   ├── 33.05 UDPCLIENT PROGRAMMING
│   │   ├── Create UdpClient Objects
│   │   ├── Bind UDP Receiver to a Port
│   │   ├── Send Datagrams with SendAsync()
│   │   ├── Receive Datagrams with ReceiveAsync()
│   │   ├── Read Remote Sender EndPoint
│   │   ├── Send and Receive UTF-8 Messages
│   │   ├── Implement a UDP Sender
│   │   ├── Implement a UDP Receiver
│   │   ├── Configure UDP Broadcast
│   │   ├── Join Multicast Groups
│   │   ├── Validate Datagram Sizes
│   │   ├── Add Message IDs and Acknowledgments
│   │   └── Handle Timeouts and Missing Responses
│   │
│   ├── 33.06 IPv4, IPv6, AND SOCKET OPTIONS
│   │   ├── Create IPv4 Socket Connections
│   │   ├── Create IPv6 Socket Connections
│   │   ├── Configure Socket.DualMode
│   │   ├── Handle IPv4-Mapped IPv6 Addresses
│   │   ├── Configure Socket.NoDelay
│   │   ├── Configure Socket Keep-Alive
│   │   ├── Set SendBufferSize and ReceiveBufferSize
│   │   ├── Configure Address Reuse
│   │   ├── Bind to Specific Local Interfaces
│   │   └── Handle Platform-Specific Socket Options
│   │
│   ├── 33.07 SOCKET ERROR HANDLING AND RECONNECTION
│   │   ├── Catch SocketException
│   │   ├── Inspect SocketErrorCode
│   │   ├── Catch IOException during Stream Operations
│   │   ├── Handle OperationCanceledException
│   │   ├── Detect Server Disconnects
│   │   ├── Implement Reconnection Loops
│   │   ├── Apply Exponential Backoff
│   │   ├── Limit Reconnection Attempts
│   │   ├── Use CancellationTokenSource for Deadlines
│   │   ├── Avoid Duplicate Processing after Reconnection
│   │   └── Clean Up Failed Connections
│   │
│   ├── 33.08 ADVANCED SOCKET DATA PROCESSING
│   │   ├── Queue Messages with Channel<T>
│   │   ├── Configure BoundedChannelOptions
│   │   ├── Rent Buffers with ArrayPool<byte>.Shared
│   │   ├── Return Rented Buffers Safely
│   │   ├── Use System.IO.Pipelines
│   │   ├── Read Streaming Data with PipeReader
│   │   ├── Write Streaming Data with PipeWriter
│   │   ├── Use SocketAsyncEventArgs
│   │   └── Reduce Allocations in High-Volume Socket Applications
│   │
│   └── 33.09 PRACTICAL SOCKET APPLICATIONS
│       ├── Build a TCP Echo Client and Server
│       ├── Build a Multi-Client TCP Chat Server
│       ├── Build a UDP Message Sender and Receiver
│       ├── Build a TCP File Transfer Application
│       ├── Build a Length-Prefixed JSON TCP Service
│       ├── Build a Reconnecting TCP Client
│       ├── Build a Connection Status Monitor
│       └── Test Socket Applications on localhost
│
├── 34. HTTP CLIENT
│   │
│   ├── 34.01 HTTPCLIENT FUNDAMENTALS
│   │   ├── Create HttpClient Objects
│   │   ├── Reuse HttpClient Instances
│   │   ├── Configure BaseAddress
│   │   ├── Call GetAsync()
│   │   ├── Call PostAsync()
│   │   ├── Call PutAsync()
│   │   ├── Send PATCH Requests
│   │   ├── Call DeleteAsync()
│   │   ├── Read Response Content with ReadAsStringAsync()
│   │   ├── Read Response Bytes with ReadAsByteArrayAsync()
│   │   ├── Pass CancellationToken to Requests
│   │   └── Handle HttpRequestException
│   │
│   ├── 34.02 HTTP REQUEST AND RESPONSE PROGRAMMING
│   │   ├── Create HttpRequestMessage
│   │   ├── Configure HttpMethod and RequestUri
│   │   ├── Send Requests with SendAsync()
│   │   ├── Read HttpResponseMessage
│   │   ├── Inspect StatusCode
│   │   ├── Check IsSuccessStatusCode
│   │   ├── Use EnsureSuccessStatusCode()
│   │   ├── Read Response Headers
│   │   ├── Configure Request Headers
│   │   ├── Set Authorization Headers
│   │   ├── Read Error Response Bodies
│   │   ├── Handle Empty Responses
│   │   ├── Configure HTTP Version and VersionPolicy
│   │   └── Dispose Request and Response Messages
│   │
│   ├── 34.03 JSON API COMMUNICATION
│   │   ├── Create Request DTO Classes and Records
│   │   ├── Create Response DTO Classes and Records
│   │   ├── Deserialize with GetFromJsonAsync<T>()
│   │   ├── Deserialize with ReadFromJsonAsync<T>()
│   │   ├── Serialize with JsonSerializer.Serialize()
│   │   ├── Create JsonContent
│   │   ├── Send JSON with PostAsJsonAsync()
│   │   ├── Send JSON with PutAsJsonAsync()
│   │   ├── Configure JsonSerializerOptions
│   │   ├── Handle JsonException
│   │   ├── Handle Null JSON Results
│   │   └── Validate Response Content Types
│   │
│   ├── 34.04 FORM DATA AND FILE UPLOADS
│   │   ├── Create StringContent
│   │   ├── Create ByteArrayContent
│   │   ├── Create StreamContent
│   │   ├── Create FormUrlEncodedContent
│   │   ├── Create MultipartFormDataContent
│   │   ├── Add Form Fields
│   │   ├── Attach Files to Multipart Requests
│   │   ├── Upload Files with HttpClient
│   │   ├── Set Content-Type Correctly
│   │   └── Handle Upload Failures and Cancellation
│   │
│   ├── 34.05 HTTP STREAMING AND DOWNLOADS
│   │   ├── Use HttpCompletionOption.ResponseHeadersRead
│   │   ├── Read Response Streams with ReadAsStreamAsync()
│   │   ├── Download Files with FileStream
│   │   ├── Copy Streams with CopyToAsync()
│   │   ├── Download Large Files without Full Buffering
│   │   ├── Report Download Progress
│   │   ├── Limit Download Size
│   │   ├── Configure Transfer Deadlines
│   │   ├── Use Range Headers for Resume Requests
│   │   ├── Validate Partial Content Responses
│   │   └── Remove Incomplete Files after Failures
│   │
│   ├── 34.06 HTTPCLIENT HANDLER CONFIGURATION
│   │   ├── Create SocketsHttpHandler
│   │   ├── Configure PooledConnectionLifetime
│   │   ├── Configure PooledConnectionIdleTimeout
│   │   ├── Configure MaxConnectionsPerServer
│   │   ├── Configure ConnectTimeout
│   │   ├── Configure HttpClient.Timeout
│   │   ├── Enable AutomaticDecompression
│   │   ├── Configure Automatic Redirects
│   │   ├── Configure CookieContainer
│   │   ├── Configure WebProxy
│   │   └── Manage Connection Pool Lifetimes
│   │
│   ├── 34.07 IHTTPCLIENTFACTORY
│   │   ├── Install Microsoft.Extensions.Http Where Required
│   │   ├── Register Clients with AddHttpClient()
│   │   ├── Inject IHttpClientFactory
│   │   ├── Create Clients with CreateClient()
│   │   ├── Configure Named HttpClient Instances
│   │   ├── Create Typed HttpClient Classes
│   │   ├── Register Typed Clients with Dependency Injection
│   │   ├── Configure BaseAddress and Default Headers
│   │   ├── ConfigurePrimaryHttpMessageHandler()
│   │   ├── Configure Handler Lifetime
│   │   ├── Bind API Settings from appsettings.json
│   │   └── Manage Typed Client and Handler Lifetimes
│   │
│   ├── 34.08 DELEGATINGHANDLER PROGRAMMING
│   │   ├── Create a Class Derived from DelegatingHandler
│   │   ├── Override SendAsync()
│   │   ├── Call base.SendAsync()
│   │   ├── Register with AddHttpMessageHandler()
│   │   ├── Add Bearer Tokens to Outgoing Requests
│   │   ├── Add Correlation IDs
│   │   ├── Measure HTTP Request Duration
│   │   ├── Log Request and Response Metadata
│   │   ├── Store Per-Request Data in HttpRequestMessage.Options
│   │   ├── Handle Concurrent Requests Safely
│   │   └── Test Handler Execution Order
│   │
│   ├── 34.09 HTTP RETRIES AND RESILIENCE
│   │   ├── Install Microsoft.Extensions.Http.Resilience
│   │   ├── Register AddStandardResilienceHandler()
│   │   ├── Configure Retry Attempts
│   │   ├── Configure Exponential Backoff
│   │   ├── Configure Retry Jitter
│   │   ├── Handle HTTP 429 and Retry-After
│   │   ├── Select Retryable HTTP Status Codes
│   │   ├── Handle Transient Network Exceptions
│   │   ├── Configure Attempt Timeouts
│   │   ├── Configure Total Request Timeouts
│   │   ├── Configure Circuit Breakers
│   │   ├── Avoid Unsafe Retries for Non-Idempotent Operations
│   │   └── Avoid Duplicate Retry Pipelines
│   │
│   ├── 34.10 HTTPCLIENT TESTING
│   │   ├── Create Fake HttpMessageHandler Classes
│   │   ├── Override HttpMessageHandler.SendAsync()
│   │   ├── Return Fake HttpResponseMessage Objects
│   │   ├── Test GET and POST Requests
│   │   ├── Verify URLs and Query Parameters
│   │   ├── Verify Request Headers
│   │   ├── Verify JSON Request Bodies
│   │   ├── Test HTTP 400, 401, 404, and 500 Responses
│   │   ├── Test Invalid JSON Responses
│   │   ├── Simulate Network Exceptions
│   │   ├── Test Cancellation Behavior
│   │   ├── Verify Retry Attempts
│   │   └── Test against a Local HTTP API
│   │
│   └── 34.11 PRACTICAL HTTPCLIENT APPLICATIONS
│       ├── Build a REST API Consumer
│       ├── Build a CRUD Client for an ASP.NET Core API
│       ├── Build an API Client with Bearer Authentication
│       ├── Build a JSON POST/PUT/PATCH Client
│       ├── Build a Multipart File Upload Client
│       ├── Build a Large File Downloader
│       ├── Build a Typed API Client using IHttpClientFactory
│       ├── Build a Logging DelegatingHandler
│       ├── Build a Resilient HTTP API Client
│       └── Build Unit Tests for HTTP Requests
│
└── 35. NETWORK SECURITY
    │
    ├── 35.01 HTTPS AND TLS PROGRAMMING
    │   ├── Send HTTPS Requests with HttpClient
    │   ├── Use Operating-System TLS Defaults
    │   ├── Configure SocketsHttpHandler.SslOptions
    │   ├── Inspect TLS Handshake Failures
    │   ├── Handle HttpRequestException for TLS Errors
    │   ├── Keep Certificate Validation Enabled
    │   ├── Configure TLS Options Only When Required
    │   └── Separate TLS Security from API Authentication
    │
    ├── 35.02 X509 CERTIFICATE PROGRAMMING
    │   ├── Use X509Certificate2
    │   ├── Load Certificates with X509CertificateLoader
    │   ├── Load PFX Files with LoadPkcs12FromFile()
    │   ├── Load PEM Certificates with CreateFromPemFile()
    │   ├── Read Subject and Issuer
    │   ├── Read NotBefore and NotAfter
    │   ├── Check HasPrivateKey
    │   ├── Open Certificate Stores with X509Store
    │   ├── Search Certificates with X509Certificate2Collection.Find()
    │   ├── Validate Certificate Chains with X509Chain
    │   └── Dispose Certificate Objects
    │
    ├── 35.03 CERTIFICATE VALIDATION AND MANAGEMENT
    │   ├── Create Development Certificates with dotnet dev-certs
    │   ├── Trust Local HTTPS Development Certificates
    │   ├── Diagnose Expired Certificates
    │   ├── Diagnose Untrusted Certificate Authorities
    │   ├── Diagnose Hostname Mismatches
    │   ├── Inspect SslPolicyErrors
    │   ├── Inspect X509ChainStatus
    │   ├── Configure Private Certificate Authority Trust
    │   ├── Read Certificate Locations from Configuration
    │   ├── Protect Certificate Passwords
    │   ├── Check Certificate Expiration Dates
    │   └── Test Renewed Certificates
    │
    ├── 35.04 SSLSTREAM PROGRAMMING
    │   ├── Create SslStream from NetworkStream
    │   ├── Configure SslClientAuthenticationOptions
    │   ├── Configure SslServerAuthenticationOptions
    │   ├── Set TargetHost
    │   ├── Set ServerCertificate
    │   ├── Authenticate Client with AuthenticateAsClientAsync()
    │   ├── Authenticate Server with AuthenticateAsServerAsync()
    │   ├── Read and Write Encrypted Stream Data
    │   ├── Handle TLS Authentication Exceptions
    │   ├── Cancel TLS Handshakes
    │   └── Dispose Failed Connections
    │
    ├── 35.05 MUTUAL TLS AND CLIENT CERTIFICATES
    │   ├── Load Client Certificates
    │   ├── Configure Client Certificates for HttpClient
    │   ├── Configure Client Certificates for SslStream
    │   ├── Request Client Certificates on the Server
    │   ├── Validate Client Certificate Chains
    │   ├── Verify Client Certificate Identity
    │   ├── Check IsMutuallyAuthenticated
    │   ├── Handle Missing Client Certificates
    │   └── Build a Local mTLS Client and Server
    │
    ├── 35.06 PROXY AUTHENTICATION
    │   ├── Create WebProxy Objects
    │   ├── Configure Proxy Addresses
    │   ├── Configure NetworkCredential
    │   ├── Configure Proxy Credentials on HTTP Handlers
    │   ├── Use Default Proxy Credentials Where Supported
    │   ├── Handle HTTP 407 Proxy Authentication Required
    │   ├── Configure Proxy Bypass Rules
    │   ├── Keep Proxy and API Credentials Separate
    │   └── Avoid Logging Proxy Passwords
    │
    ├── 35.07 SECURE NETWORK APPLICATION PROGRAMMING
    │   ├── Validate URLs with Uri.TryCreate()
    │   ├── Restrict Allowed URL Schemes
    │   ├── Restrict Allowed Hosts and Ports
    │   ├── Restrict Outbound Network Destinations
    │   ├── Validate Redirect Destinations
    │   ├── Handle DNS Changes Safely
    │   ├── Set Maximum Message Sizes
    │   ├── Set Maximum Download Sizes
    │   ├── Limit Concurrent Network Connections
    │   ├── Configure Network Operation Deadlines
    │   ├── Protect Bearer Tokens and Cookies
    │   ├── Redact Sensitive Headers from Logs
    │   └── Avoid Disabling Certificate Validation
    │
    ├── 35.08 NETWORK LOGGING AND DIAGNOSTICS
    │   ├── Log Network Operations with ILogger<T>
    │   ├── Log HttpRequestException and SocketException
    │   ├── Record HTTP Status Codes
    │   ├── Record Request Duration with Stopwatch
    │   ├── Add Correlation IDs
    │   ├── Trace Requests with Activity
    │   ├── Use System.Diagnostics.Metrics
    │   ├── Inspect HTTP Diagnostics
    │   ├── Inspect Socket Diagnostics
    │   ├── Use dotnet-counters
    │   ├── Use dotnet-trace
    │   ├── Compare Requests with curl
    │   └── Diagnose Connection Pool and Resource Problems
    │
    └── 35.09 PRACTICAL NETWORK SECURITY APPLICATIONS
        ├── Build an HTTPS API Client
        ├── Build a Certificate Information Viewer
        ├── Build a Certificate Expiration Checker
        ├── Build an SslStream Client and Server
        ├── Build a Mutual TLS Demo Application
        ├── Build an Authenticated Proxy HTTP Client
        ├── Build a Secure File Transfer over TLS
        ├── Build a Network Error Logging Utility
        └── Test Certificate and Connection Failures
```
