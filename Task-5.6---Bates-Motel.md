## Task 5.6 - Bates Motel

### Description
This program allows users to book a room in Bates Motel using a menu where you can book a room, vacate one room, vacate all rooms, see all rooms and see management information of the motel depending on what the user enters. The motel has a total of 20 rooms and each room has a maximum capacity of four.

### Use Case Diagram
![image](https://user-images.githubusercontent.com/58303547/75626976-0db67380-5bc4-11ea-8490-9e34da49bf2d.png)

**Choose Motel Menu**: This displays a menu where the user can book a room, vacate one room, vacate all rooms, see all rooms and see management information of the motel

**Book Room**: This method allows the user to book a room in the motel

**Vacate One Room**: This allows the user to vacate a room

**Show All Rooms**: This method shows all the rooms in  the motel and displays the number of people staying in each room

**Vacate All Rooms**: This method allows the user to vacate all rooms

**Management Information**: This displays information about the motel, including rooms currently booked, total number of guests and how many empty rooms there are

**Get Room Number**: The user is asked to select a room to book or vacate

**Get Number Of Guests**: The user is asked how many guests they want to book

### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75381719-2aeff700-58d1-11ea-9ad9-201a07feba1b.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75280900-30ccd600-5806-11ea-8373-4eedab7e2526.png)
![image](https://user-images.githubusercontent.com/58303547/75281045-74bfdb00-5806-11ea-875f-8b867a05237c.png)
![image](https://user-images.githubusercontent.com/58303547/75281079-8a350500-5806-11ea-8f88-1914259091e2.png)
![image](https://user-images.githubusercontent.com/58303547/75281116-97ea8a80-5806-11ea-9887-4ff529a9fce2.png)

### Testing
| Test                    | Data       | Expected                                                                     | Actual                                                                       | Comments   |
|-------------------------|------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------|------------|
| Book Room 1             | Guests: 3  | 3 Guests Booked Into Room 1                                                  | 3 Guests Booked Into Room 1                                                  | Works Well |
| Book Room 1 again       | Guests: 3  | Sorry This room is already booked                                            | Sorry This room is already booked                                            | Works Well |
| Book Room 2             | Guests: 6  | 3 Guests Booked Into Room 1                                                  | 3 Guests Booked Into Room 1                                                  | Works Well |
| Vacate One Room         | Room No: 1 | Vacates Room Number 1                                                        | Vacates Room Number 1                                                        | Works Well |
| Vacate All Rooms        | Vacate     | Vacates All Rooms                                                            | Vacates All Rooms                                                            | Works Well |
| Display All Rooms       | Display    | Show How Many Guests In Each Room                                            | Show How Many Guests In Each Room                                            | Works Well |
| Management  Information | Display    | Show rooms currently booked total number of guests and Amount of Empty Rooms | Show rooms currently booked total number of guests and Amount of Empty Rooms | Works Well |

### Success Evaluation
This program allows users to book a room at a motel, with the limit of people allowed per room being 4 and it is impossible to double book. You can also see the number of guests currently in every room from 1 to 20. The user can also vacate a single room so that more people can book it or empty the whole motel. There is also management information which shows how many rooms are currently booked, how many guests are in the whole hotel and the number of available rooms. This is constantly updated when new people book a room or when the room is vacated. However, this program will also crash if a number isn't entered when choosing a room or number of guests to book or vacate.