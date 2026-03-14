# -Hotel-Management-System-
This project is a simple Hotel Management System developed using pure Java. It allows users to manage hotel operations such as viewing available rooms, booking rooms for customers, handling check-ins and checkouts, and maintaining customer records.The system demonstrates basic object-oriented programming concepts and menu-driven application design.
import java.util.*;
Code:
public class HotelManagementSystem {

    static class Room {
        int roomNo;
        String type;
        int price;
        boolean available = true;
        String customerName = "";

        Room(int roomNo, String type, int price) {
            this.roomNo = roomNo;
            this.type = type;
            this.price = price;
        }
    }

    static ArrayList<Room> rooms = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {

        // Sample dataset
        rooms.add(new Room(101, "Single", 1500));
        rooms.add(new Room(102, "Double", 2500));
        rooms.add(new Room(103, "Deluxe", 4000));
        rooms.add(new Room(104, "Single", 1500));
        rooms.add(new Room(105, "Double", 2500));

        int choice;

        do {
            System.out.println("\n===== HOTEL MANAGEMENT SYSTEM =====");
            System.out.println("1. View Rooms");
            System.out.println("2. Book Room");
            System.out.println("3. Checkout");
            System.out.println("4. View Records");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");

            choice = sc.nextInt();
            switch(choice) {
                case 1:
                    viewRooms();
                    break;

                case 2:
                    bookRoom();
                    break;

                case 3:
                    checkout();
                    break;
                case 4:
                    viewRecords();
                    break;

                case 5:
                    System.out.println("Thank you for using the system!");
                    break;
                default:
                    System.out.println("Invalid choice!");
            }
        } while(choice != 5);
    }

    static void viewRooms() {
        System.out.println("\nRoom No\tType\tPrice\tStatus");

        for(Room r : rooms) {
            String status = r.available ? "Available" : "Occupied";
            System.out.println(r.roomNo + "\t" + r.type + "\t" + r.price + "\t" + status);
        }
    }

    static void bookRoom() {
        System.out.print("Enter room number: ");
        int rno = sc.nextInt();
        sc.nextLine();

        for(Room r : rooms) {
            if(r.roomNo == rno) {

                if(r.available) {
                    System.out.print("Enter customer name: ");
                    r.customerName = sc.nextLine();
                    r.available = false;
                    System.out.println("Room booked successfully!");
                } 
                else {
                    System.out.println("Room already occupied!");
                }
                return;
            }
        }

        System.out.println("Room not found!");
    }

    static void checkout() {
        System.out.print("Enter room number: ");
        int rno = sc.nextInt();

        for(Room r : rooms) {
            if(r.roomNo == rno) {

                if(!r.available) {
                    System.out.println("Customer: " + r.customerName);
                    System.out.println("Bill Amount: " + r.price);

                    r.available = true;
                    r.customerName = "";

                    System.out.println("Checkout completed.");
                } 
                else {
                    System.out.println("Room is already empty.");
                }
                return;
            }
        }

        System.out.println("Room not found!");
    }

    static void viewRecords() {
        System.out.println("\nOccupied Rooms:");

        for(Room r : rooms) {
            if(!r.available) {
                System.out.println("Room " + r.roomNo + " - " +r.customerName);
            }
        }
    }
}
Output:
===== HOTEL MANAGEMENT SYSTEM =====
1. View Rooms
2. Book Room
3. Checkout
4. View Records
5. Exit
Enter choice: 1

Room No	Type	Price	Status
101	Single	1500	Available
102	Double	2500	Available
103	Deluxe	4000	Available
104	Single	1500	Available
105	Double	2500	Available

===== HOTEL MANAGEMENT SYSTEM =====
1. View Rooms
2. Book Room
3. Checkout
4. View Records
5. Exit
Enter choice: 2
Enter room number: 103
Enter customer name: Nihar Reddy
Room booked successfully!

===== HOTEL MANAGEMENT SYSTEM =====
1. View Rooms
2. Book Room
3. Checkout
4. View Records
5. Exit
Enter choice: 3
Enter room number: 103
Customer: Nihar Reddy
Bill Amount: 4000
Checkout completed.

===== HOTEL MANAGEMENT SYSTEM =====
1. View Rooms
2. Book Room
3. Checkout
4. View Records
5. Exit
Enter choice: 4

Occupied Rooms:

===== HOTEL MANAGEMENT SYSTEM =====
1. View Rooms
2. Book Room
3. Checkout
4. View Records
5. Exit
Enter choice: 5
Thank you for using the system!

=== Code Execution Successful ===
