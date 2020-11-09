We'll need 4 subroutines, these will be:

## main_menu
Gives user a selection of which subroutine they want to pick

## check_in

- Asks user for details,
- Assigns them a booking ID
- Calculates and shows available rooms
- Stores data in user array, and changes the room they chose in the availableRooms array to false

## book_table
- Input, validate booking ID
- Calculates and shows user free tables according to number of guests in that booking
- Asks user for input and whether they want to book 7pm or 9pm
- Changes availability of tables at times user has selected to false
- adds 