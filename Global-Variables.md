For our global variables we'll need:

# Check in:
## An array of user details:

```
userDetails[6][7][20] = 
["bookingID (EG: "Smith24") ",
 "numGuests (EG: "5") ",
 "boardType (EG: "FB") ",
 "lengthOfStay (EG: "3") ",
 "dailyWakeupCall (EG: "true") ",
 "numTablesBooked (EG: "1") ",
 "guestAge (EG: "65")",
 "roomNum (EG: "2") "
] ["bookingID", "numGuests"...]
```
## An array (booleans) of rooms and whether or not they're taken:

```
availableRooms[true, true, true, true, true, true]
```

# Dinner Table Booking:
## An array of tables and whether or not they're taken

```
availableTables[2][3] = 
[true, true, true] // whether tables Endor, Naboo and Tatooine are available at 7pm
[true, true, true] // whether tables Endor, Naboo and Tatooine are available at 9pm
```

# CheckOut
No global variables needed here