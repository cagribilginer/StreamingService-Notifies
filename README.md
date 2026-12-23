# Streaming Service Notifications

A small Java model of a streaming platform, written for a university lab in 2023 to practise inheritance and polymorphism. It tells users about movies and series in the genres they like.

- Users like and unlike genres and can have several devices.
- Every device gets its own notification, on a phone or a computer.
- Free users see an ad at the end, premium users see their notification count.
- Usernames and titles have to be unique.

`StreamingService` matches media with users, and `Main.java` runs a sample.

## Run

Needs JDK 8 or newer.

```bash
git clone https://github.com/cagribilginer/StreamingService-Notifies.git
cd StreamingService-Notifies
javac -d out src/*/*/*.java
java -cp out streaming.Main
```
