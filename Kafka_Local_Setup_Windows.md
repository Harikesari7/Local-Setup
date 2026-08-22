# Kafka Local Setup – Windows 11 25H2

## Prerequisite: JDK Setup

Make sure JDK is installed and configured before starting the Kafka setup.

---

## Step 1: Download Kafka

Download Kafka from the official Apache Kafka website:

https://kafka.apache.org/community/downloads/

---

## Step 2: Extract the Downloaded ZIP Folder

Extract the downloaded Kafka ZIP file.

---

## Step 3: Move the Extracted Folder

Move the extracted Kafka folder to your preferred directory.

For example:

```text
C:\Users\<username>\kafka_2.13-4.3.1
```

---

## Step 4: Open Command Prompt

Open Command Prompt and navigate to your Kafka directory:

```cmd
cd C:\Users\<username>\kafka_2.13-4.3.1
```

Press **Enter**.

---

## Step 5: Generate a UUID

Run the following command:

```cmd
.\bin\windows\kafka-storage.bat random-uuid
```

Copy the generated UUID somewhere temporarily.

---

## Step 6: Configure `server.properties`

Open:

```text
config\server.properties
```

Find the following line:

```properties
log.dirs=/tmp/kraft-combined-logs
```

Change it to your Kafka directory's log location:

```properties
log.dirs=C:/Users/<username>/kafka_2.13-4.3.1/kafka-logs
```

> Use your actual Kafka directory instead of `<username>`.

Save the file.

---

## Step 7: Format Kafka Storage

Run the following command:

```cmd
.\bin\windows\kafka-storage.bat format --standalone -t <Your_UUID> -c .\config\server.properties
```

Replace `<Your_UUID>` with the UUID generated in Step 5.

For example:

```cmd
.\bin\windows\kafka-storage.bat format --standalone -t xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx -c .\config\server.properties
```

---

## Step 8: Start Kafka

Run:

```cmd
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

If you get an error like:

```text
'wmic' is not recognized as an internal or external command,
operable program or batch file.
```

open:

```text
.\bin\windows\kafka-server-start.bat
```

in Notepad.

### Replace

```bat
SetLocal

IF ["%KAFKA_LOG4J_OPTS%"] EQU [""] (
    set KAFKA_LOG4J_OPTS=-Dlog4j2.configurationFile=%~dp0../../config/log4j2.yaml
)

IF ["%KAFKA_HEAP_OPTS%"] EQU [""] (
    rem detect OS architecture
    wmic os get osarchitecture | find /i "32-bit" >nul 2>&1
    IF NOT ERRORLEVEL 1 (
        rem 32-bit OS
        set KAFKA_HEAP_OPTS=-Xmx512M -Xms512M
    ) ELSE (
        rem 64-bit OS
        set KAFKA_HEAP_OPTS=-Xmx1G -Xms1G
    )
)

"%~dp0kafka-run-class.bat" kafka.Kafka %*

EndLocal
```

### With

```bat
SetLocal

IF ["%KAFKA_LOG4J_OPTS%"] EQU [""] (
    set KAFKA_LOG4J_OPTS=-Dlog4j2.configurationFile=%~dp0../../config/log4j2.yaml
)

IF ["%KAFKA_HEAP_OPTS%"] EQU [""] (
    rem 64-bit OS
    set KAFKA_HEAP_OPTS=-Xmx1G -Xms1G
)

"%~dp0kafka-run-class.bat" kafka.Kafka %*

EndLocal
```

Save the file.

Then run:

```cmd
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

This will start the Kafka server.

> **Note:** The `wmic` workaround above is relevant when using a Windows installation where `wmic` is unavailable, such as Windows 11 25H2.

---

## Step 9: Confirm Kafka Server Is Running

Keep the Kafka server Command Prompt window open.

A successful startup will show a message similar to:

```text
INFO [KafkaRaftServer nodeId=1] Kafka Server started
```

This confirms that the Kafka server has started successfully.

---

## Step 10: Create a Kafka Topic

Open a **second Command Prompt**.

Navigate to your Kafka directory:

```cmd
cd C:\Users\<username>\kafka_2.13-4.3.1
```

Create a topic:

```cmd
.\bin\windows\kafka-topics.bat --create --topic <your_topic_name> --bootstrap-server localhost:9092
```

For example:

```cmd
.\bin\windows\kafka-topics.bat --create --topic demo-topic --bootstrap-server localhost:9092
```

A successful command will show:

```text
Created topic demo-topic.
```

---

## Step 11: Start the Kafka Producer

In the second Command Prompt, run:

```cmd
.\bin\windows\kafka-console-producer.bat --topic demo-topic --bootstrap-server localhost:9092
```

You will see:

```text
>
```

You can now type messages, for example:

```text
Hi Kafka!
```

Press **Enter** to send the message.

---

## Step 12: Start the Kafka Consumer

Open a **third Command Prompt**.

Navigate to your Kafka directory:

```cmd
cd C:\Users\<username>\kafka_2.13-4.3.1
```

Run:

```cmd
.\bin\windows\kafka-console-consumer.bat --topic demo-topic --from-beginning --bootstrap-server localhost:9092
```

The consumer should display messages from the `demo-topic`.

For example:

```text
Hi Kafka!
Hello, Kafka!
Kafka is working!
```

---

## Important Note About `--from-beginning`

The `--from-beginning` option tells the consumer to read existing messages from the beginning of the topic.

Kafka stores messages in the topic even after a consumer reads them. Therefore, when you start a consumer with `--from-beginning`, previously stored messages may appear again.

For normal consumer-group testing, you can instead use:

```cmd
.\bin\windows\kafka-console-consumer.bat --topic demo-topic --bootstrap-server localhost:9092 --group demo-group
```

This allows Kafka to track the consumer group's committed offsets.

---

# Kafka Local Setup Completed! 🎉

You now have a basic Kafka setup running locally with:

```text
Windows 11 25H2
        │
        ▼
Java 21
        │
        ▼
Kafka 4.3.1
        │
        ▼
KRaft Mode
        │
        ▼
Kafka Broker
        │
        ├── Topic: demo-topic
        │
        ├── Producer
        │
        └── Consumer
```
