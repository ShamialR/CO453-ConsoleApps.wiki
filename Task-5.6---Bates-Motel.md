## Task 5.6 - Bates Motel

### Description
This program allows users to book a room in Bates Motel using a menu where you can book a room, vacate one room, vacate all rooms, see all rooms and see management information of the motel depending on what the user enters. The motel has a total of 20 rooms and each room has a maximum capacity of four.

### Use Case Diagram

### Class Diagram
![image](https://user-images.githubusercontent.com/58303547/75381719-2aeff700-58d1-11ea-9ad9-201a07feba1b.png)

### Screen Shots
![image](https://user-images.githubusercontent.com/58303547/75280900-30ccd600-5806-11ea-8373-4eedab7e2526.png)
![image](https://user-images.githubusercontent.com/58303547/75281045-74bfdb00-5806-11ea-875f-8b867a05237c.png)
![image](https://user-images.githubusercontent.com/58303547/75281079-8a350500-5806-11ea-8f88-1914259091e2.png)
![image](https://user-images.githubusercontent.com/58303547/75281116-97ea8a80-5806-11ea-9887-4ff529a9fce2.png)

### Testing

### Success Evaluation
This program allows users to book a room at a motel, with the limit of people allowed per room being 4 and it is impossible to double book. You can also see the number of guests currently in every room from 1 to 20. The user can also vacate a single room so that more people can book it or empty the whole motel. There is also management information which shows how many rooms are currently booked, how many guests are in the whole hotel and the number of available rooms. This is constantly updated when new people book a room or when the room is vacated. However, this program will also crash if a number isn't entered when choosing a room or number of guests to book or vacate.