# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
```
server
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Waiting for client...")
c, addr = s.accept()

while True:
    data = c.recv(1024).decode()

    if data == "exit":
        break

    print("Frame received:", data)
    c.send("ACK".encode())

c.close()
s.close()
client
import socket

s = socket.socket()
s.connect(('localhost', 8000))

n = int(input("Enter number of frames: "))
w = int(input("Enter window size: "))

frames = [input("Enter frame: ") for i in range(n)]

i = 0

while i < n:
    for j in range(i, min(i + w, n)):
        s.send(frames[j].encode())
        print("Frame sent:", frames[j])

    for j in range(i, min(i + w, n)):
        ack = s.recv(1024).decode()
        print("Acknowledgement received:", ack)

    i += w

s.send("exit".encode())
s.close()
```
## OUPUT
<img width="1917" height="1078" alt="Screenshot 2026-12-02 083035" src="https://github.com/user-attachments/assets/5a62c30f-b744-486f-8d7e-cfa2aebe1555" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
