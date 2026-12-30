# Verification

Sample outputs below are written from the configuration, they are not a recorded run.

## 1. Reachability
From PC0, Command Prompt:
```
C:\> ping 192.168.1.1
C:\> ping 192.168.1.100
```
Both replies should come back.

## 2. AAA is configured on R1
```
R1# show running-config | include aaa
aaa new-model
aaa authentication login MR group tacacs+ local
```

## 3. Server is defined
```
R1# show running-config | include tacacs
tacacs-server host 192.168.1.100 key ...
```

## 4. Remote login
On Server0 turn the AAA service On, add client R1 and a user (see the README). From PC0 open the Telnet / SSH Client and connect to 192.168.1.1. R1 asks for the user name and password, and the prompt `R1>` appears after a correct pair.
