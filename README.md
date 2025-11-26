import java.util.*;

class Reservation {
    String pnr;
    String name;
    String trainNo;
    String trainName;
    String classType;
    String date;
    String from;
    String to;

    Reservation(String pnr, String name, String trainNo, String trainName,
                String classType, String date, String from, String to) {
        this.pnr = pnr;
        this.name = name;
        this.trainNo = trainNo;
        this.trainName = trainName;
        this.classType = classType;
        this.date = date;
        this.from = from;
        this.to = to;
    }

    void display() {
        System.out.println("\n----- Reservation Details -----");
        System.out.println("PNR Number: " + pnr);
        System.out.println("Passenger Name: " + name);
        System.out.println("Train No: " + trainNo);
        System.out.println("Train Name: " + trainName);
        System.out.println("Class: " + classType);
        System.out.println("Date of Journey: " + date);
        System.out.println("From: " + from);
        System.out.println("To: " + to);
        System.out.println("--------------------------------\n");
    }
}

public class OnlineReservationSystem {
    static Scanner sc = new Scanner(System.in);
    static Map<String, Reservation> database = new HashMap<>();

    public static void main(String[] args) {
        System.out.println("===== ONLINE RESERVATION SYSTEM =====");

        if (login()) {
            int choice;
            do {
                System.out.println("\n1. Make Reservation");
                System.out.println("2. Cancel Reservation");
                System.out.println("3. Exit");
                System.out.print("Enter your choice: ");
                choice = sc.nextInt();

                switch (choice) {
                    case 1: makeReservation(); break;
                    case 2: cancelReservation(); break;
                    case 3: System.out.println("Thank you for using the system!"); break;
                    default: System.out.println("Invalid choice!");
                }
            } while (choice != 3);
        }
    }

    // LOGIN FORM
    static boolean login() {
        System.out.print("Enter Login ID: ");
        String id = sc.next();
        System.out.print("Enter Password: ");
        String pass = sc.next();

        if (id.equals("admin") && pass.equals("1234")) {
            System.out.println("Login successful!\n");
            return true;
        } else {
            System.out.println("Invalid login. Access denied.");
            return false;
        }
    }

    // RESERVATION SYSTEM
    static void makeReservation() {
        System.out.println("\n--- Reservation Form ---");

        System.out.print("Enter Passenger Name: ");
        String name = sc.next();

        System.out.print("Enter Train Number: ");
        String trainNo = sc.next();

        // Auto train name (Sample)
        String trainName = "Express Train";

        System.out.print("Enter Class Type (Sleeper/AC): ");
        String classType = sc.next();

        System.out.print("Enter Date of Journey (DD-MM-YYYY): ");
        String date = sc.next();

        System.out.print("From: ");
        String from = sc.next();

        System.out.print("To: ");
        String to = sc.next();

        // Generate unique PNR
        String pnr = "PNR" + (int)(Math.random() * 100000);

        Reservation r = new Reservation(pnr, name, trainNo, trainName,
                classType, date, from, to);

        database.put(pnr, r);

        System.out.println("\nReservation Successful! Your PNR: " + pnr);
        r.display();
    }

    // CANCELLATION SYSTEM
    static void cancelReservation() {
        System.out.print("\nEnter PNR Number to Cancel: ");
        String pnr = sc.next();

        if (database.containsKey(pnr)) {
            Reservation r = database.get(pnr);
            r.display();

            System.out.print("Do you really want to cancel? (yes/no): ");
            String confirm = sc.next();

            if (confirm.equalsIgnoreCase("yes")) {
                database.remove(pnr);
                System.out.println("Reservation Cancelled Successfully!");
            } else {
                System.out.println("Cancellation Aborted.");
            }
        } else {
            System.out.println("Invalid PNR Number!");
        }
    }
}
