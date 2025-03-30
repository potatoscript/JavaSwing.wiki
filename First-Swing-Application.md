# 🎨 **Creating Your First Swing Application** 🖥️



## 🧩 **Step 1: Create a New Java Project**

### 🎛️ **Using IntelliJ IDEA**

1. 🖥️ **Open IntelliJ IDEA.**
2. Click **New Project**.
3. Select **Java** and click **Next**.
4. Name your project `MyFirstSwingApp`.
5. Choose a location for your project and click **Finish**.
6. Right-click on `src` and select **New → Java Class**.
7. Name the class `HelloSwing`.

---

### 🎛️ **Using Eclipse**

1. 🖥️ **Open Eclipse.**
2. Click **File → New → Java Project**.
3. Name your project `MyFirstSwingApp` and click **Finish**.
4. Right-click on `src` and choose **New → Class**.
5. Name the class `HelloSwing`.

---

## 📝 **Step 2: Write Basic Swing Code**

Create a new class called `HelloSwing` and add the following code:

```java
import javax.swing.*;

public class HelloSwing {
    public static void main(String[] args) {
        // Create the JFrame (Main Window)
        JFrame frame = new JFrame("🎉 My First Swing Application!");

        // Create a JLabel with text
        JLabel label = new JLabel("👋 Hello, Swing World!", SwingConstants.CENTER);

        // Add the label to the frame
        frame.add(label);

        // Set frame size and close operation
        frame.setSize(400, 200);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Make the frame visible
        frame.setVisible(true);
    }
}
```

---

## 👩‍🎨 **Step 3: Explanation of the Code**

### 📚 **Main Components:**
| Component | Description | Code |
|-----------|-------------|------|
| `JFrame` | Main application window | `JFrame frame = new JFrame("Title")` |
| `JLabel` | Displays text or icons | `JLabel label = new JLabel("Hello")` |
| `setSize()` | Sets the width and height of the frame | `frame.setSize(400, 200)` |
| `setDefaultCloseOperation()` | Closes the application on window close | `JFrame.EXIT_ON_CLOSE` |
| `setVisible(true)` | Displays the frame | `frame.setVisible(true)` |

---

## 🖥️ **Step 4: Run Your Swing Application**

### ▶️ **Using IntelliJ IDEA**
1. Click the **Run** icon ▶️ next to `HelloSwing`.
2. Alternatively, press `Shift + F10` to run the application.
3. You will see a window that looks like this:

```
+----------------------------------+
|                                  |
|      👋 Hello, Swing World!      |
|                                  |
+----------------------------------+
```

---

### ▶️ **Using Eclipse**
1. Right-click on `HelloSwing.java` and select **Run As → Java Application**.
2. You will see the same window as above.

---

## 🔥 **Step 5: Add Basic Components**

Let’s add more GUI components to make the application interactive.

---

### 📚 **Example 1: Add a Button and Text Field**

```java
import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class ButtonExample {
    public static void main(String[] args) {
        // Create JFrame
        JFrame frame = new JFrame("🎨 Button and Text Field Example");
        
        // Create a JPanel for layout
        JPanel panel = new JPanel();
        panel.setLayout(new FlowLayout());

        // Create a JTextField
        JTextField textField = new JTextField(20);
        
        // Create a JButton
        JButton button = new JButton("👋 Say Hello");

        // Add action listener to button
        button.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                String name = textField.getText();
                JOptionPane.showMessageDialog(frame, "🎉 Hello, " + name + "!");
            }
        });

        // Add components to panel
        panel.add(textField);
        panel.add(button);

        // Add panel to frame
        frame.add(panel);

        // Set frame properties
        frame.setSize(400, 150);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);
    }
}
```

---

### 📝 **Explanation:**
- 🎨 **JPanel:** A container that holds other components.
- 🎮 **JButton:** A button that triggers an action.
- 📝 **JTextField:** An input box where users can enter text.
- 📢 **JOptionPane:** Displays a popup message.

---

### 👩‍💻 **Output:**
```
+-----------------------------------+
| [  Enter your name  ] [👋 Say Hello] |
+-----------------------------------+
```
🎉 When the button is clicked, a popup appears:
```
🎉 Hello, [Your Name]!
```

---

## 🎨 **Step 6: Using Layouts in Swing**

### 🔲 **What is a Layout Manager?**

A **Layout Manager** arranges Swing components in a specific order or pattern. Common layout managers include:

| Layout Manager | Description | Code |
|----------------|-------------|------|
| `FlowLayout` | Arranges components in a row | `panel.setLayout(new FlowLayout())` |
| `BorderLayout` | Places components at North, South, East, West, and Center | `frame.setLayout(new BorderLayout())` |
| `GridLayout` | Arranges components in rows and columns | `frame.setLayout(new GridLayout(2, 2))` |
| `BoxLayout` | Arranges components in a vertical or horizontal line | `panel.setLayout(new BoxLayout(panel, BoxLayout.Y_AXIS))` |

---

### 🔥 **Example 2: Using BorderLayout**

```java
import javax.swing.*;
import java.awt.*;

public class BorderLayoutExample {
    public static void main(String[] args) {
        // Create JFrame
        JFrame frame = new JFrame("🖥️ BorderLayout Example");

        // Create buttons
        JButton button1 = new JButton("North");
        JButton button2 = new JButton("South");
        JButton button3 = new JButton("East");
        JButton button4 = new JButton("West");
        JButton button5 = new JButton("Center");

        // Set BorderLayout
        frame.setLayout(new BorderLayout());

        // Add buttons to the frame
        frame.add(button1, BorderLayout.NORTH);
        frame.add(button2, BorderLayout.SOUTH);
        frame.add(button3, BorderLayout.EAST);
        frame.add(button4, BorderLayout.WEST);
        frame.add(button5, BorderLayout.CENTER);

        // Set frame properties
        frame.setSize(400, 200);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);
    }
}
```

---

### 👩‍💻 **Output:**
```
+-------------------------------+
|           North                |
+---------+-----------+---------+
|  West   |  Center    |  East   |
+---------+-----------+---------+
|           South                |
+-------------------------------+
```

---

## 🕹️ **Step 7: Handling Button Clicks**

### 🎮 **How to Handle Button Events?**
To handle button clicks in Swing, you use an **ActionListener**. It listens for user actions and responds to them.

---

### 🎉 **Example 3: Button Click Example**

```java
import javax.swing.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class ButtonClickExample {
    public static void main(String[] args) {
        // Create JFrame
        JFrame frame = new JFrame("🎮 Button Click Example");

        // Create a button
        JButton button = new JButton("Click Me! 🎉");

        // Add ActionListener to the button
        button.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                JOptionPane.showMessageDialog(frame, "🎯 Button Clicked!");
            }
        });

        // Add button to the frame
        frame.add(button);
        
        // Set frame properties
        frame.setSize(300, 200);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);
    }
}
```

---

### 👩‍💻 **Output:**
```
+----------------------------+
|                            |
|   🎉 Click Me!              |
|                            |
+----------------------------+
```
*When the button is clicked, a popup appears:*
```
🎯 Button Clicked!
```

---

## 🎁 **Step 8: Customizing the Look and Feel**

To give your Swing application a native look and feel, add this before creating the JFrame:

```java
try {
    UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
} catch (Exception e) {
    e.printStackTrace();
}
```

---

## 📦 **Step 9: Run and Package Your Application**

### ▶️ **Run the Application**
- Open **Command Prompt/Terminal**.
- Navigate to your Java project directory.
- Compile:
```bash
javac HelloSwing.java
```
- Run:
```bash
java HelloSwing
```

### 📦 **Create a JAR File**
```bash
jar cvfe HelloSwing.jar HelloSwing *.class
```

