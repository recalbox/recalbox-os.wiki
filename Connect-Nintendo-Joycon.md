### Connect Nintendo Joycon with Recalbox

Attention this technique takes load every joycon as two independent levers, no possibility of gathering joycon in a single lever.

- Remove the joycons of the Nintendo Switch, then press the small black button placed between buttons L and R.

This operation will be to renew when the lever goes out.

- Find the Mac address of your lever:

Via putty online of order, seize this order by validating by enter.
```
 bluetoothctl 
```
- Your lever is recognized in the form:

```
- [NEW DEVICE AA:88:EB:D2:59:34 JOY-CON] ( R )
```

Note the PIMP address of your lever ! !

- Then type the following commands one after the other:

```
agent on
default-agent
power on
scan on
```
- Wait until bluetoothctl shows your device, then type these commands:
```
pair AA:88:EB:D2:59:34
connect AA:88:EB:D2:59:34
trust AA:88:EB:D2:59:34
```
- If these commands(orders) return ``` successful ```, then your joycon is connected to your recalbox.
Meeting(Appointment) in the option of levers to configure touches.