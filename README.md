# The_Arc
## Project Roadmap: Five Stages of Development

> **CipherTalk** is a messaging application that transforms ordinary
> messages into a custom, machine-readable representation before
> transmitting them. The recipient's application reverses the
> transformation and displays the original message.
>
> The custom representation is a product feature---not a substitute for
> cryptography. Genuine confidentiality must come from established
> end-to-end encryption.

------------------------------------------------------------------------

## Table of Contents

1.  [Project Vision](#1-project-vision)
2.  [System Overview](#2-system-overview)
3.  [Stage 1 --- Secret Language
    Engine](#3-stage-1--secret-language-engine)
4.  [Stage 2 --- Private Messaging
    Application](#4-stage-2--private-messaging-application)
5.  [Stage 3 --- Intelligent and Dynamic Language
    Engine](#5-stage-3--intelligent-and-dynamic-language-engine)
6.  [Stage 4 --- Secure Communication
    Infrastructure](#6-stage-4--secure-communication-infrastructure)
7.  [Stage 5 --- Blockchain
    Integration](#7-stage-5--blockchain-integration)
8.  [Technology Stack](#8-technology-stack)
9.  [Development Principles](#9-development-principles)
10. [Milestones and Completion
    Checklist](#10-milestones-and-completion-checklist)

------------------------------------------------------------------------

## 1. Project Vision

CipherTalk aims to provide a familiar messaging experience with an
additional, custom message-transformation layer.

A sender writes a normal message. The application transforms it into a
CipherTalk representation, encrypts it, and sends the encrypted payload.
The recipient's application decrypts the payload, reverses the
transformation, and displays the original message.

### Example

**Original message**

``` text
I will meet you tomorrow at 8 PM.
```

**Illustrative CipherTalk representation**

``` text
Q7X-91M-K2P-8L4
```

The example code is illustrative only. A real implementation must define
an unambiguous message format, dictionary/version handling, and error
handling. The custom code itself must not be treated as secure
encryption.

### Product goals

-   Make message transformation automatic and transparent to users.
-   Support custom and conversation-specific vocabularies.
-   Preserve the ability to read older messages after dictionary
    updates.
-   Protect message contents with established end-to-end encryption.
-   Support reliable one-to-one messaging, with group messaging as a
    later extension.
-   Explore blockchain for decentralised identity and public-key
    verification---not for storing private messages.

------------------------------------------------------------------------

## 2. System Overview

### High-level architecture

``` mermaid
flowchart TD
    A["Sender: CipherTalk app"] --> B["Message composer"]
    B --> C["CipherTalk language engine"]
    C --> D["Message serialisation and version metadata"]
    D --> E["End-to-end encryption"]
    E --> F["Encrypted payload"]
    F --> G["Messaging server / delivery network"]
    G --> H["Recipient's device"]
    H --> I["End-to-end decryption"]
    I --> J["Language engine: reverse transformation"]
    J --> K["Original message displayed"]

    L["Identity and public-key verification"] -.-> E
    M["Blockchain identity registry (Stage 5)"] -.-> L
```

### Separation of responsibilities

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  CipherTalk language engine          Converts ordinary text into a
                                      custom representation and reverses
                                      the conversion

  Cryptographic engine                Provides confidentiality,
                                      integrity, authentication and key
                                      management

  Messaging service                   Routes and delivers encrypted
                                      messages

  Database                            Stores accounts, conversation
                                      metadata and encrypted message
                                      payloads

  Blockchain identity layer           Supports verifiable identity and
                                      public-key references, if adopted
  -----------------------------------------------------------------------

**Important:** The messaging server should not receive plaintext
messages or users' private encryption keys. Public blockchains should
not contain private messages, private keys, or sensitive chat metadata.

------------------------------------------------------------------------

## 3. Stage 1 --- Secret Language Engine

**Level:** Beginner to Intermediate\
**Primary objective:** Build the core transformation engine
independently of networking, databases and blockchain.

### Features and modules

  -----------------------------------------------------------------------
  Module                              Responsibility
  ----------------------------------- -----------------------------------
  Dictionary Engine                   Maps supported words or expressions
                                      to representations

  Encoding Engine                     Converts text into CipherTalk
                                      representation

  Decoding Engine                     Reverses the transformation

  Sentence Processor                  Handles spaces, punctuation,
                                      numbers and casing

  Dictionary Manager                  Adds, edits, removes and validates
                                      mappings

  Unknown-word Handler                Defines how words absent from the
                                      dictionary are represented

  Format Validator                    Detects malformed or ambiguous
                                      encoded messages
  -----------------------------------------------------------------------

### Example workflow

Input:

``` text
Hello Bob, how are you?
```

Illustrative output:

``` text
AX19 BX42, QP71 MN83?
```

The recipient-side decoder should reconstruct the exact original text.

### Engineering challenges

-   Avoid ambiguous mappings.
-   Handle words that are not in the dictionary.
-   Preserve punctuation, whitespace and numbers.
-   Define how casing and Unicode characters are handled.
-   Make encoding and decoding reversible.
-   Introduce dictionary version identifiers from the beginning.

### Suggested implementation

-   Java
-   JUnit for unit tests
-   JSON or another clearly specified format for initial dictionary
    storage

### Completion criteria

-   [ ] A user can enter ordinary text.
-   [ ] The engine can transform the text.
-   [ ] The engine can reverse the transformation.
-   [ ] Punctuation, numbers and whitespace are preserved.
-   [ ] Unknown words are handled predictably.
-   [ ] Invalid or ambiguous representations are rejected.
-   [ ] Automated tests cover normal and edge cases.

**Deliverable:** A standalone Java-based CipherTalk Language Engine.

------------------------------------------------------------------------

## 4. Stage 2 --- Private Messaging Application

**Level:** Intermediate\
**Primary objective:** Turn the language engine into a working messaging
application for two users.

### Features and modules

  Module                   Responsibility
  ------------------------ ------------------------------------------
  User Registration        Creates user accounts
  Authentication           Handles login and logout
  Contact Management       Lets users find and add contacts
  Chat Engine              Manages conversations
  Message Transformation   Applies the CipherTalk representation
  Message Display          Reverses the representation for display
  Message Storage          Stores message records
  Delivery Status          Tracks sent, delivered and failed states

### Message flow

``` mermaid
sequenceDiagram
    participant Alice
    participant AppA as Alice's CipherTalk app
    participant Server as Messaging server
    participant AppB as Bob's CipherTalk app
    participant Bob

    Alice->>AppA: Types ordinary message
    AppA->>AppA: Transform message
    AppA->>Server: Send transformed test payload
    Server->>AppB: Deliver payload
    AppB->>AppB: Reverse transformation
    AppB->>Bob: Display original message
```

This stage is a functional prototype, not yet a secure production
messaging service. Do not use sensitive or private messages until Stage
4's end-to-end encryption and security work is complete.

### Suggested implementation

-   **Backend:** Java + Spring Boot
-   **Frontend:** React.js
-   **Database:** PostgreSQL
-   **Real-time delivery:** WebSocket
-   **Testing:** JUnit and frontend tests

### Completion criteria

-   [ ] Users can register and authenticate.
-   [ ] Users can find and add contacts.
-   [ ] Two users can exchange messages in real time.
-   [ ] Outgoing messages are transformed automatically.
-   [ ] Incoming messages are reconstructed automatically.
-   [ ] Conversations and message history are available.
-   [ ] Delivery failures are handled clearly.

**Deliverable:** A working two-user CipherTalk messaging application.

------------------------------------------------------------------------

## 5. Stage 3 --- Intelligent and Dynamic Language Engine

**Level:** Intermediate to Advanced\
**Primary objective:** Make the language transformation system
personalised, flexible and robust across conversations and dictionary
updates.

### Features and modules

#### 5.1 Personalised dictionaries

Allow users or conversation participants to configure vocabulary
mappings.

Example:

  Phrase       Example representation
  ------------ ------------------------
  Call me      KX-91
  Meet me      QP-17
  Good night   MN-83

These are examples of representation, not cryptographic keys.

#### 5.2 Dynamic representation

The same phrase may have different representations in different
conversations or dictionary versions.

#### 5.3 Conversation-specific dictionaries

Each conversation can have its own dictionary configuration and version
history.

#### 5.4 Dictionary synchronisation

When a dictionary changes, authorised participants need to receive the
update securely. The application must define what happens when a
participant is offline.

#### 5.5 Version management

Every transformed message should carry enough non-sensitive metadata to
identify the format and dictionary version needed for decoding.

Example:

``` text
MESSAGE_ID: 1024
CONVERSATION_ID: C001
LANGUAGE_VERSION: 3
PAYLOAD: QP71-MN83
```

The eventual encrypted message envelope should protect sensitive
metadata where appropriate.

### Engineering challenges

-   Keep sender and recipient dictionary states synchronised.
-   Preserve access to older messages.
-   Handle offline users and delayed updates.
-   Prevent conflicting dictionary edits.
-   Define migration rules when a representation format changes.
-   Avoid treating a secret dictionary as a security mechanism.

### Completion criteria

-   [ ] Users can create or configure dictionaries.
-   [ ] Conversations can use separate dictionary versions.
-   [ ] The same phrase can have different representations.
-   [ ] Dictionary updates are synchronised securely.
-   [ ] Old messages remain readable after updates.
-   [ ] Version mismatches and missing mappings produce safe errors.

**Deliverable:** A dynamic, personalised CipherTalk Language Engine.

------------------------------------------------------------------------

## 6. Stage 4 --- Secure Communication Infrastructure

**Level:** Advanced\
**Primary objective:** Protect message contents with genuine end-to-end
encryption and robust key management.

The custom language representation does not provide confidentiality.
Anyone who learns the mapping could reverse it. Security must therefore
come from established cryptographic protocols and careful
implementation.

### Features and modules

  -----------------------------------------------------------------------
  Module                              Responsibility
  ----------------------------------- -----------------------------------
  Identity Key Generation             Creates device/user cryptographic
                                      identity keys

  Key Agreement                       Establishes shared secrets between
                                      participants

  Message Encryption                  Encrypts messages before they leave
                                      the sender's device

  Message Decryption                  Decrypts messages on authorised
                                      recipient devices

  Authentication and Integrity        Detects forged or modified messages

  Key Rotation                        Updates keys and session material

  Replay Protection                   Rejects duplicate or stale message
                                      attempts

  Secure Local Storage                Protects private keys and sensitive
                                      local data

  Device Management                   Handles adding, removing and
                                      verifying devices
  -----------------------------------------------------------------------

### Secure message flow

``` mermaid
flowchart TD
    A["Alice writes a message"] --> B["CipherTalk transformation"]
    B --> C["Message serialisation"]
    C --> D["End-to-end encryption"]
    D --> E["Encrypted payload"]
    E --> F["Messaging server"]
    F --> G["Bob's device"]
    G --> H["End-to-end decryption"]
    H --> I["Reverse CipherTalk transformation"]
    I --> J["Bob reads original message"]
```

### Security requirements

-   The server should only handle encrypted message contents.
-   Private keys must remain under the control of the user's devices.
-   Message authenticity and integrity must be verified.
-   Key changes must be handled safely and communicated to users.
-   Replayed messages must not trigger duplicate actions.
-   Backups and device recovery must not silently undermine end-to-end
    encryption.
-   Group messaging needs a carefully designed group-key management
    strategy.

### Recommended approach

Study established protocols and implementations, particularly the Signal
Protocol and Double Ratchet design. Use vetted cryptographic libraries;
do not invent an encryption algorithm or build a new key-exchange
protocol for this project.

### Completion criteria

-   [ ] Messages are encrypted on the sender's device.
-   [ ] Messages are decrypted only on authorised recipient devices.
-   [ ] The server cannot read message contents.
-   [ ] Tampered messages are rejected.
-   [ ] Replay attempts are handled.
-   [ ] Key changes and device changes are handled safely.
-   [ ] Security tests and an independent review are completed before
    production claims.

**Deliverable:** CipherTalk Secure Messaging System.

------------------------------------------------------------------------

## 7. Stage 5 --- Blockchain Integration

**Level:** Advanced\
**Primary objective:** Explore decentralised identity and verifiable
public-key information.

Blockchain should complement the secure messaging architecture, not
replace its cryptographic or delivery components.

### Features and modules

  -----------------------------------------------------------------------
  Module                              Responsibility
  ----------------------------------- -----------------------------------
  Decentralised Identity              Establishes verifiable identity
                                      references

  Public-Key Registry                 Publishes or references public-key
                                      information

  Identity Verification               Helps users verify the identity/key
                                      association

  Key Revocation                      Records or communicates revoked key
                                      information

  Identity History                    Provides an auditable record of
                                      identity changes

  Smart Contracts                     Implements registry rules where
                                      appropriate
  -----------------------------------------------------------------------

### Example identity-verification flow

``` mermaid
sequenceDiagram
    participant Alice
    participant App as Alice's CipherTalk app
    participant Registry as Identity registry
    participant Bob

    Alice->>App: Starts a conversation with Bob
    App->>Registry: Request Bob's identity/key reference
    Registry-->>App: Return verifiable public information
    App->>App: Verify identity information and key status
    App->>Bob: Establish secure messaging session
    Bob-->>Alice: Exchange end-to-end encrypted messages
```

A blockchain record alone does not prove that a real-world person owns
an identity. The application still needs a trustworthy enrolment,
verification, key-replacement and recovery process.

### What should and should not go on-chain

  Suitable for consideration             Must remain off-chain
  -------------------------------------- --------------------------------
  Public identity references             Plaintext messages
  Public-key references or commitments   Private keys
  Key revocation information             Private chat history
  Registry and verification events       Sensitive personal information
  Minimal identity status data           Encryption secrets

Even public-key updates and timestamps can reveal relationships or
activity patterns. Minimise on-chain data and assess privacy
implications before deployment.

### Suggested implementation

-   Solidity for smart contracts, if required
-   Ethereum-compatible test network
-   Java/Spring Boot integration
-   A suitable decentralised identity approach, such as W3C
    Decentralized Identifiers (DIDs), where appropriate

### Completion criteria

-   [ ] Users can establish decentralised identity references.
-   [ ] Public-key information can be verified.
-   [ ] Key replacement and revocation are supported.
-   [ ] Identity recovery is designed and tested.
-   [ ] Private messages and private keys remain off-chain.
-   [ ] Blockchain outages do not expose message contents or break
    established secure sessions unnecessarily.

**Deliverable:** CipherTalk Decentralised Secure Communication Platform.

------------------------------------------------------------------------

## 8. Technology Stack

The stack can evolve as the project grows.

  Area                        Suggested technology                         Stage
  --------------------------- ------------------------------------------ -------
  Core language engine        Java                                             1
  Unit testing                JUnit                                            1
  Frontend                    React.js                                         2
  Backend APIs                Spring Boot                                      2
  Database                    PostgreSQL                                       2
  Real-time messaging         WebSocket                                        2
  Dynamic dictionary engine   Java modules and versioned data                  3
  Cryptographic protocols     Established, vetted libraries                    4
  Key storage                 OS secure storage / appropriate keystore         4
  Smart contracts             Solidity                                         5
  Blockchain integration      Ethereum-compatible test network                 5
  Decentralised identity      W3C DID-compatible approach                      5

The exact cryptographic library and protocol integration should be
selected after reviewing platform support, maintenance status, security
audits and compatibility requirements.

------------------------------------------------------------------------

## 9. Development Principles

1.  **Build incrementally:** Every stage should produce a working,
    testable result.
2.  **Keep modules separate:** Language transformation, cryptography,
    messaging and blockchain identity should have clear interfaces.
3.  **Do not confuse encoding with encryption:** A custom dictionary is
    not a security boundary.
4.  **Use established cryptography:** Do not design proprietary
    encryption algorithms.
5.  **Version message formats:** Older messages must remain
    interpretable.
6.  **Minimise sensitive data:** Do not place message contents or
    private keys on-chain.
7.  **Test failure cases:** Include offline users, delayed delivery,
    missing dictionary versions, key changes and malformed messages.
8.  **Avoid premature decentralisation:** First prove that the messaging
    and security architecture works.

------------------------------------------------------------------------

## 10. Milestones and Completion Checklist

  Milestone   Target outcome
  ----------- ---------------------------------------------------------
  Stage 1     Demonstrate the secret language
  Stage 2     Demonstrate communication between two users
  Stage 3     Demonstrate personalised and dynamic representations
  Stage 4     Demonstrate genuine end-to-end security
  Stage 5     Demonstrate decentralised identity and key verification

### Overall project checklist

-   [ ] Stage 1: Secret Language Engine
-   [ ] Stage 2: Private Messaging Application
-   [ ] Stage 3: Intelligent and Dynamic Language Engine
-   [ ] Stage 4: Secure Communication Infrastructure
-   [ ] Stage 5: Blockchain Integration

### Final vision

CipherTalk aims to combine a distinctive message-transformation
experience with secure, familiar messaging and optional decentralised
identity infrastructure.

**Your words. Your code. Your privacy.**
