# Zookeeper 🦁

A focused console application simulating a camera monitoring system for a zoo. This project demonstrates the use of Java **Text Blocks**, **Lists**, and loop-based user interaction to render complex ASCII art animations of various animals.

## 📋 Features

* **Habitat Monitoring:** Switch between different animal habitats using their numeric ID.
* **ASCII Art Rendering:** Displays detailed ASCII representations of animals including Camels, Lions, Deer, Geese, Bats, and Rabbits.
* **Continuous Loop:** The application runs continuously, allowing the user to check multiple habitats until they decide to exit.
* **Modern Java Syntax:** Utilizes Java Text Blocks (`"""`) for clean and readable multi-line string management.

## 📷 Preview

When you select the **Camel** habitat (Index 0):

```text
Switching on the camera in the camel habitat...
 ___.-''''-.
/___  @    |
',,,,.     |         _.'''''''._
     '     |        /           \
     |     \    _.-'             \
     |      '.-'                  '-.
     |                               ',
     |                                '',
      ',,-,                           ':;
           ',,| ;,,                 ,' ;;
              ! ; !'',,,',',,,,'!  ;   ;:
             : ;  ! !       ! ! ;  ;   :;
             ; ;   ! !      ! !  ; ;   ;,
            ; ;    ! !     ! !   ; ;
            ; ;    ! !    ! !     ; ;
           ;,,      !,!   !,!     ;,;
           /_I      L_I   L_I     /_I
Look at that! Our little camel is sunbathing!
```

## 🚀 Getting Started

### Prerequisites
* **Java Development Kit (JDK) 15** or higher.
    * *Note:* This project uses **Text Blocks** (`"""`), which were standardized in Java 15. It will not compile on Java 8 or 11.

### Installation

1.  Clone the repository:
    ```bash
    git clone [https://github.com/TU_USUARIO/zookeeper.git](https://github.com/TU_USUARIO/zookeeper.git)
    ```
2.  Navigate to the source folder:
    ```bash
    cd zookeeper/src
    ```
3.  Compile the project:
    ```bash
    javac Main.java
    ```
4.  Run the application:
    ```bash
    java Main
    ```

## 🎮 Usage

Upon running the program, the system will ask for a habitat number. Enter the corresponding ID to view the animal:

| ID | Animal |
| :--- | :--- |
| `0` | Camel 🐪 |
| `1` | Lion 🦁 |
| `2` | Deer 🦌 |
| `3` | Goose 🪿 |
| `4` | Bat 🦇 |
| `5` | Rabbit 🐇 |

To close the monitoring system, simply type:
```text
exit
```

## 🛠️ Technologies
* Java SE (JDK 15+)
* Standard I/O (Scanner)
* ASCII Art

## 🔮 Future Improvements
* Implement exception handling for non-integer inputs (currently throws `NumberFormatException`).
* Add a visual menu to list available animals on startup.
* Refactor to Object-Oriented Programming (Animal classes).