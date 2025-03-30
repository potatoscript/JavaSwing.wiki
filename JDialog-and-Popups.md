# 🎯 **JDialog and Popups in Java Swing** 💬

---

## 📝 **What are JDialog and Popups?**

In Java Swing, a **`JDialog`** is a special type of window used to display information or ask for user input in a modal or non-modal fashion. Popups are typically temporary windows that appear over the main window, often to display messages, warnings, or gather user responses.

- **`JDialog`**: A pop-up window that can either block the main window (modal) or allow interaction with the main window (non-modal).
- **Popups**: Informational windows or dialogues that typically appear as alerts or confirmations to the user.

---

## ✅ **Features of JDialog and Popups:**

- **User Interaction**: Gather information or confirm actions from users.
- **Modal vs Non-Modal**: Modal dialogs block interaction with the main window, while non-modal dialogs allow interaction with the rest of the application.
- **Customization**: Customize the appearance of dialogs and popups to match the application theme.

---

## 📚 **Step 1: Creating a Simple JDialog**

A **JDialog** is often used to ask for user input or display information. Let’s start by creating a simple modal dialog that displays a message.

---

### 📝 **Example: Creating a Simple JDialog**

```java
import javax.swing.*;
import java.awt.*;

public class SimpleJDialogExample {
    public static void main(String[] args) {
        // Create a JFrame
        JFrame frame = new JFrame("JDialog Example");

        // Set the frame properties
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(300, 200);
        frame.setLocationRelativeTo(null); // Center the frame

        // Create a JButton that triggers the JDialog
        JButton showDialogButton = new JButton("Show Message");

        showDialogButton.addActionListener(e -> {
            // Create the JDialog
            JDialog dialog = new JDialog(frame, "Message", true); // true for modal
            dialog.setSize(200, 100);
            dialog.setLocationRelativeTo(frame); // Center the dialog

            // Add a label to the dialog
            JLabel messageLabel = new JLabel("This is a JDialog!", SwingConstants.CENTER);
            dialog.add(messageLabel, BorderLayout.CENTER);

            // Display the dialog
            dialog.setVisible(true);
        });

        frame.add(showDialogButton, BorderLayout.CENTER);

        // Show the JFrame
        frame.setVisible(true);
    }
}
```

---

### 🎨 **Explanation**

- **`JDialog dialog = new JDialog(frame, "Message", true);`**  
  - Creates a modal **JDialog** with the parent window `frame`, the title `"Message"`, and `true` indicating it is modal (blocks interaction with the main window).
  
- **`dialog.setSize(200, 100);`**  
  - Sets the size of the dialog window.
  
- **`dialog.setVisible(true);`**  
  - Makes the dialog visible when the button is clicked.

---

### 👩‍🎨 **Output:**

When you click the **Show Message** button in the main window, a pop-up dialog appears with the message **"This is a JDialog!"**.

---

## 🎯 **Step 2: Creating Non-Modal JDialog**

A **non-modal** dialog allows interaction with the main window while the dialog is open. Let’s modify the previous example to create a non-modal dialog.

---

### 📝 **Example: Creating a Non-Modal JDialog**

```java
import javax.swing.*;
import java.awt.*;

public class NonModalJDialogExample {
    public static void main(String[] args) {
        // Create a JFrame
        JFrame frame = new JFrame("Non-Modal JDialog Example");

        // Set the frame properties
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(300, 200);
        frame.setLocationRelativeTo(null);

        // Create a JButton that triggers the non-modal JDialog
        JButton showDialogButton = new JButton("Show Non-Modal Message");

        showDialogButton.addActionListener(e -> {
            // Create the non-modal JDialog
            JDialog dialog = new JDialog(frame, "Non-Modal Message", false); // false for non-modal
            dialog.setSize(200, 100);
            dialog.setLocationRelativeTo(frame);

            // Add a label to the dialog
            JLabel messageLabel = new JLabel("This is a non-modal JDialog!", SwingConstants.CENTER);
            dialog.add(messageLabel, BorderLayout.CENTER);

            // Display the dialog
            dialog.setVisible(true);
        });

        frame.add(showDialogButton, BorderLayout.CENTER);

        // Show the JFrame
        frame.setVisible(true);
    }
}
```

---

### 🎨 **Explanation**

- **`JDialog dialog = new JDialog(frame, "Non-Modal Message", false);`**  
  - Here, we create a **non-modal** dialog by passing `false` as the third argument, allowing the user to interact with the main window even when the dialog is open.

---

### 👩‍🎨 **Output:**

When you click the **Show Non-Modal Message** button, a non-modal dialog appears with the message **"This is a non-modal JDialog!"**, and you can still interact with the main window.

---

## 🎯 **Step 3: Creating a JOptionPane (Simple Popups)**

**JOptionPane** provides an easy way to create pop-up dialogues with different types of messages (e.g., information, warnings, error messages).

---

### 📝 **Example: Creating a Simple Popup with JOptionPane**

```java
import javax.swing.*;

public class JOptionPaneExample {
    public static void main(String[] args) {
        // Show an information message
        JOptionPane.showMessageDialog(null, "This is an info message!", "Info", JOptionPane.INFORMATION_MESSAGE);

        // Show a warning message
        JOptionPane.showMessageDialog(null, "This is a warning!", "Warning", JOptionPane.WARNING_MESSAGE);

        // Show an error message
        JOptionPane.showMessageDialog(null, "This is an error message!", "Error", JOptionPane.ERROR_MESSAGE);
    }
}
```

---

### 🎨 **Explanation**

- **`JOptionPane.showMessageDialog(...)`**  
  - This method shows a simple pop-up dialog with a message. The first argument is the parent component (set to `null` for a simple popup), the second argument is the message, the third is the title, and the last argument specifies the type of message (e.g., information, warning, error).

---

### 👩‍🎨 **Output:**

Three popups will appear sequentially, each displaying a different type of message:
1. **Information**: "This is an info message!"
2. **Warning**: "This is a warning!"
3. **Error**: "This is an error message!"

---

## 🎯 **Step 4: Confirm Dialog with JOptionPane**

**JOptionPane** can also be used for confirmation dialogs, where the user can select **Yes** or **No** options.

---

### 📝 **Example: Creating a Confirmation Dialog**

```java
import javax.swing.*;

public class ConfirmDialogExample {
    public static void main(String[] args) {
        int response = JOptionPane.showConfirmDialog(null, "Do you want to exit?", "Confirm Exit", JOptionPane.YES_NO_OPTION);

        if (response == JOptionPane.YES_OPTION) {
            System.out.println("User chose Yes");
        } else {
            System.out.println("User chose No");
        }
    }
}
```

---

### 🎨 **Explanation**

- **`JOptionPane.showConfirmDialog(...)`**  
  - This method shows a confirmation dialog with **Yes** and **No** buttons. Based on the user’s response, you can handle the action.

---

### 👩‍🎨 **Output:**

A confirmation dialog appears asking **"Do you want to exit?"**. If **Yes** is selected, it prints **"User chose Yes"** to the console, and if **No** is selected, it prints **"User chose No"**.


