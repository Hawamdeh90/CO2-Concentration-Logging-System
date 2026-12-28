# CO₂ Concentration Logging System

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Client%2FServer-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Educational%20prototype-informational?style=flat-square)

A Java client-server prototype for recording carbon dioxide (CO₂) concentration measurements. The project illustrates how distributed software can collect structured observations and preserve a timestamped record for later analysis.

## System overview

A researcher enters a user identifier, postcode and CO₂ concentration in parts per million (ppm) through a command-line client. The client transmits the observation to a server over a TCP socket. The server records the observation and its timestamp in a CSV file.

```text
Command-line client
        |
     TCP socket
        |
Java server (four-worker thread pool)
        |
Timestamped CSV log
```

## Key features

- Client-server communication using Java sockets.
- A fixed-size executor with four workers for handling client connections.
- Timestamped measurements in a structured CSV log.
- Configurable server address and port.
- Basic numeric parsing and exception handling.

## Technical implementation

| Component | Responsibility |
| --- | --- |
| [Client.java](src/client/Client.java) | Prompts for inputs and sends the observation to the server. |
| [Server.java](src/server/Server.java) | Opens the listening socket, initialises the CSV file and distributes incoming connections. |
| [ClientHandler.java](src/server/ClientHandler.java) | Receives inputs, parses the concentration and appends a timestamped record. |

## Run locally

Requirements: a Java Development Kit (JDK 8 or later) and a terminal. No third-party libraries are required by the implementation.

Compile from the repository root:

```sh
javac -d build src/server/Server.java src/server/ClientHandler.java src/client/Client.java
```

Start the server:

```sh
java -cp build Server 8080
```

In a second terminal, start the client and explicitly connect to your local server:

```sh
java -cp build Client 127.0.0.1 8080
```

Use synthetic inputs only, for example user ID `demo-001`, postcode `DEMO` and concentration `420`. The server creates `co2_data.csv` in its working directory.

CSV schema:

```csv
Timestamp,UserID,Postcode,CO2_ppm
2025-02-04 12:00:00,demo-001,DEMO,420.0
```

The example row is illustrative. The commands are provided from source inspection, not from a newly executed integration test.

## Academic and technical relevance

This earlier software-engineering project demonstrates experience with networked applications, concurrent request handling and structured data collection. These are transferable foundations for research on reliable software, verification and human oversight. It is not an AI model, a validated environmental measurement instrument, or an empirical study of human oversight.

## Limitations and future development

The current implementation is an educational prototype. Potential improvements include:

- Stronger input validation and CSV escaping.
- Shared coordination of concurrent writes and reliable reporting of persistence failures.
- Automated tests for data integrity, invalid input and concurrent submissions.
- Authentication, access control and encrypted transport before any real-world deployment.

Do not expose the prototype to an untrusted network or submit real personal identifiers. Generated logs are excluded by `.gitignore`. The original `co2readingsProject.zip` is retained for historical reference; the application source is now directly browsable above.

## Author

Mustafa Al Hawamdeh · [GitHub profile](https://github.com/Hawamdeh90)
