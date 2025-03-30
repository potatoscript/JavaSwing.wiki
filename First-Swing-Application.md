# 🎨 **Creating Your First Swing Application (VS Code)** 💻


## 📚 **Step 1: Prerequisites**

### 📝 **1. Install Java Development Kit (JDK)**

1. 🔍 **Check if JDK is Installed:**
   - Open **Command Prompt** or **Terminal**.
   - Type:
   ```bash
   java -version
   ```
   - If JDK is installed, it should display something like:
   ```
   java version "17.0.1" 2023-10-12 LTS
   ```
   - If JDK is not installed, proceed to the next step.

2. 📥 **Download and Install JDK:**
   - Go to [Oracle JDK Download Page](https://www.oracle.com/java/technologies/javase-downloads.html).
   - Select the appropriate version for your operating system.
   - Follow the installation steps.

---

### 🧑‍💻 **2. Install Visual Studio Code (VS Code)**

1. 📥 **Download VS Code:**
   - Go to [Visual Studio Code Download Page](https://code.visualstudio.com/).
   - Download the appropriate version for your OS.

2. 🏗️ **Install VS Code:**
   - Follow the installation instructions.
   - Launch VS Code after installation.

---

### 🔥 **3. Install Java Extension Pack in VS Code**

1. Open **VS Code**.
2. Click on the **Extensions** icon (📦) on the left sidebar.
3. Search for `Java Extension Pack`.
4. Click **Install** to install the following essential extensions:
   - ✅ **Java Extension Pack**
   - ✅ **Debugger for Java**
   - ✅ **Java Test Runner**
   - ✅ **Maven for Java**
   - ✅ **Java Language Support**
5. Wait for the installation to complete.

---

## 📝 **Step 2: Setting Up Your Java Project in VS Code**

---

### 📚 **1. Create a New Java Project**

1. Open **VS Code**.
2. Press `Ctrl + Shift + P` to open the **Command Palette**.
3. Type:
```
Java: Create Java Project
```
4. Select **Java: Create Java Project**.
5. Choose **No Build Tools** (for beginners).
6. Select a folder where you want to create your project.
7. Name the project `MySwingApp`.
8. Click **Create**.

---

### 📁 **2. Create a Java Class**

1. Open your project folder in VS Code.
2. Right-click on the `src` folder.
3. Select **New File** and name it:
```
HelloSwing.java
```
4. Open `HelloSwing.java` and add the following code:
```java
import javax.swing.*;

public class HelloSwing {
    public static void main(String[] args) {
        // Set Look and Feel
        try {
            UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
        } catch (Exception e) {
            e.printStackTrace();
        }

        // Create JFrame window
        JFrame frame = new JFrame("Hello Swing!");

        // Create JLabel with text
        JLabel label = new JLabel("👋 Hello, Swing World!", SwingConstants.CENTER);

        // Add label to the frame
        frame.add(label);

        // Set frame size and default close operation
        frame.setSize(400, 200);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Make the frame visible
        frame.setVisible(true);
    }
}
```

---

## ▶️ **Step 3: Run Your First Swing Application**

---

### 🚀 **1. Open the Terminal in VS Code**

- Press `Ctrl + ` ` (or go to **Terminal** → **New Terminal**).
- Make sure the terminal is in the project directory.
```bash
cd /path/to/MySwingApp
```

---

### 📦 **2. Compile the Java File**

- Run the following command:
```bash
javac HelloSwing.java
```
- If no errors appear, it means the code was successfully compiled. A `HelloSwing.class` file will be generated.

---

### ▶️ **3. Run the Application**

- Run the application using:
```bash
java HelloSwing
```
- A window will pop up with the text:
```
+----------------------------------+
|                                  |
|      👋 Hello, Swing World!      |
|                                  |
+----------------------------------+
```

---

## 🎨 **Step 4: Understanding Basic Swing Components**

---

### 📝 **Explanation of the Code**

✅ **JFrame:**  
- `JFrame` creates the main window of your application.  
- `setSize(400, 200)` sets the size of the window.  
- `setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE)` closes the application when the window is closed.

✅ **JLabel:**  
- `JLabel` displays text and images.  
- `SwingConstants.CENTER` centers the label content horizontally.

✅ **setLookAndFeel:**  
- This changes the appearance of the application to match the system’s look.

✅ **setVisible(true):**  
- This makes the frame visible on the screen.

---

### 📚 **Common Swing Components Overview**

| Component      | Description                   | Example Code                  |
|----------------|-------------------------------|-------------------------------|
| `JFrame`       | Main window                   | `new JFrame("Title")`         |
| `JLabel`       | Display text/icons            | `new JLabel("Hello")`         |
| `JButton`      | Button for actions            | `new JButton("Click Me")`     |
| `JTextField`   | Single-line text input        | `new JTextField(20)`          |
| `JTextArea`    | Multi-line text input         | `new JTextArea(5, 20)`        |
| `JCheckBox`    | Checkbox for options          | `new JCheckBox("Accept")`     |
| `JComboBox`    | Dropdown list for selection   | `new JComboBox(options)`      |
| `JList`        | List of selectable items      | `new JList(items)`            |
| `JPanel`       | Container for grouping items  | `new JPanel()`                |
| `JMenuBar`     | Menu bar for the application  | `new JMenuBar()`              |

---

## 🎮 **Step 5: Adding a Button and Handling Events**

---

### 🔥 **Example: Button with Click Event**

1. Open `HelloSwing.java` and replace the code with:
```java
import javax.swing.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class HelloSwing {
    public static void main(String[] args) {
        JFrame frame = new JFrame("Button Click Example");

        // Create a JButton
        JButton button = new JButton("Click Me! 🎉");

        // Add ActionListener to the button
        button.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                JOptionPane.showMessageDialog(frame, "🎯 Button Clicked!");
            }
        });

        // Add button to frame
        frame.add(button);

        // Set frame properties
        frame.setSize(300, 200);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);
    }
}
```

---

### ▶️ **2. Compile and Run Again**

1. Compile:
```bash
javac HelloSwing.java
```
2. Run:
```bash
java HelloSwing
```

---

### 👩‍🎨 **Output:**
```
+----------------------------+
|                            |
|   🎉 Click Me!              |
|                            |
+----------------------------+
```
*Clicking the button shows:*
```
🎯 Button Clicked!
```

---

## 🎁 **Step 6: Create a JAR File and Run**

---

### 📦 **1. Compile and Create JAR File**

1. Compile the project:
```bash
javac HelloSwing.java
```
2. Create a JAR file:
```bash
jar cfe HelloSwing.jar HelloSwing *.class
```

---

### ▶️ **2. Run the JAR File**

```bash
java -jar HelloSwing.jar
```
🎉 Your Swing application will open in a window!

---

## 🎨 **Bonus: Customize Look and Feel**

---

### 🎨 **1. Set Native Look and Feel**

Add the following code before creating Swing components:
```java
try {
    UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
} catch (Exception e) {
    e.printStackTrace();
}
```

### 🎨 **2. Change Look and Feel Options**

Popular Look and Feel Options:
- `javax.swing.plaf.metal.MetalLookAndFeel`
- `com.sun.java.swing.plaf.nimbus.NimbusLookAndFeel`
- `com.sun.java.swing.plaf.motif.MotifLookAndFeel`
- `UIManager.getSystemLookAndFeelClassName()` (Default system look)

