**Mosquitto port already in use**

1. Open the terminal as administrator
2. run: 
```
netstat -ano | findstr "1883"
```
3. Note four digit number after "listening"
4. Replace the XXXX with the four digit number from above and run:
```
taskkill /F /PID XXXX
``` 
5. Restart Mosquitto 

Alternative:
Go to task manages and find mosquitto. Right-click on it then you select *end task* and run try to mosquitto again. Sometimes this dont work but restarting your computer fixes the problem. Therefore the alternative about is a more accurate solution sometimes. 