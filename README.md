# Addition-Of-Two-Numbers

AIM
To design and develop an Android application using Android Studio that takes two integer values as input, performs an addition operation, and displays the calculated sum on the screen.
SOFTWARE REQUIREMENTS
- Android Studio IDE
- Java Programming Language
- XML Layout Design
- Android Emulator or Physical Android Device
APPLICATION DESCRIPTION
The application is designed to perform the basic arithmetic operation of addition.

It contains two input boxes where users can enter numerical values. An ADD button is provided to calculate the total of the entered numbers. The calculated output is displayed in a separate result field.

The application also displays the student's information at the top of the screen for identification.

Student Details:
- Name: ISRAVEL Y
- Register Number: 212225240054
ALGORITHM
Step 1: Launch Android Studio and create a new Android application project.

Step 2: Choose Java as the programming language and complete the initial project setup.

Step 3: Create the application interface using XML in the activity_main.xml file.

Step 4: Place the required UI elements in the layout:
- TextView to display student details.
- EditText to accept the first integer.
- EditText to accept the second integer.
- Button to execute the addition operation.
- TextView to indicate the result.
- EditText to show the calculated sum.
Step 5: Open the MainActivity.java file and declare the required variables for all interface components.

Step 6: Connect the XML components with Java code using the findViewById() method.

Step 7: Set an OnClickListener event for the ADD button.

Step 8: Obtain the values from both input fields and convert them into integer data types.

Step 9: Perform the addition operation and store the calculated value in a variable.

Step 10: Display the final sum in the result field and use Toast messages to notify users about empty or invalid inputs.

Step 11: Execute the application using an emulator or an Android device and verify the output.
PROGRAM
1. MainActivity.java
The Java code is developed to implement the addition functionality.

The program performs the following tasks:
- Declares and initializes the required Android UI components.
- Accepts two integer values from the user through EditText fields.
- Validates the input fields before performing the calculation.
- Converts the entered strings into integer values.
- Uses the Integer.parseInt() method for conversion.
- Adds both numbers using the arithmetic + operator.
- Stores the calculated sum in a variable.
- Displays the final output using the setText() method.
- Uses try-catch blocks to handle invalid numerical inputs.
- Displays appropriate Toast notifications when the input is empty or invalid.

PROGRAM
```
MainActivity.java



package com.example.addition_of_two_numbers;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    EditText etFirstNumber, etSecondNumber, etResult;
    Button btnAdd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        WindowCompat.enableEdgeToEdge(getWindow());
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(
                findViewById(R.id.main), (v, insets) -> {

            Insets systemBars = insets.getInsets(
                    WindowInsetsCompat.Type.systemBars());

            v.setPadding(systemBars.left, systemBars.top,
                    systemBars.right, systemBars.bottom);

            return insets;
        });

        etFirstNumber = findViewById(R.id.etFirstNumber);
        etSecondNumber = findViewById(R.id.etSecondNumber);
        etResult = findViewById(R.id.etResult);
        btnAdd = findViewById(R.id.btnAdd);

        btnAdd.setOnClickListener(v -> addNumbers());
    }

    private void addNumbers() {

        String first = etFirstNumber.getText().toString().trim();
        String second = etSecondNumber.getText().toString().trim();

        if (first.isEmpty() || second.isEmpty()) {
            etResult.setText("");
            Toast.makeText(this, "Please enter both numbers",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        try {
            int num1 = Integer.parseInt(first);
            int num2 = Integer.parseInt(second);

            long sum = (long) num1 + num2;

            etResult.setText(String.valueOf(sum));

        } catch (NumberFormatException e) {
            etResult.setText("");
            Toast.makeText(this, "Enter valid numbers",
                    Toast.LENGTH_SHORT).show();
        }
    }
}



activity_main.xml




<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/white"
    tools:context=".MainActivity">

    <!-- Student Details -->
    <TextView
        android:id="@+id/tvHeader"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:gravity="center"
        android:text="Deepika D\n212225040059"
        android:textColor="@color/black"
        android:textSize="18sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- First Number Label -->
    <TextView
        android:id="@+id/tvFirstNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="28dp"
        android:layout_marginTop="40dp"
        android:text="Enter First Number"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/tvHeader"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- First Number Input -->
    <EditText
        android:id="@+id/etFirstNumber"
        android:layout_width="0dp"
        android:layout_height="48dp"
        android:layout_marginStart="28dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="28dp"
        android:hint="First number"
        android:inputType="numberSigned"
        android:padding="10dp"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/tvFirstNumber"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Second Number Label -->
    <TextView
        android:id="@+id/tvSecondNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="28dp"
        android:layout_marginTop="24dp"
        android:text="Enter Second Number"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/etFirstNumber"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Second Number Input -->
    <EditText
        android:id="@+id/etSecondNumber"
        android:layout_width="0dp"
        android:layout_height="48dp"
        android:layout_marginStart="28dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="28dp"
        android:hint="Second number"
        android:inputType="numberSigned"
        android:padding="10dp"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/tvSecondNumber"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- ADD Button -->
    <Button
        android:id="@+id/btnAdd"
        android:layout_width="150dp"
        android:layout_height="48dp"
        android:layout_marginTop="36dp"
        android:text="ADD"
        android:textColor="@color/white"
        android:textSize="16sp"
        app:backgroundTint="@color/accent_blue"
        app:layout_constraintTop_toBottomOf="@id/etSecondNumber"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Result Label -->
    <TextView
        android:id="@+id/tvResult"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="28dp"
        android:layout_marginTop="36dp"
        android:text="Result"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/btnAdd"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Result Display -->
    <EditText
        android:id="@+id/etResult"
        android:layout_width="0dp"
        android:layout_height="48dp"
        android:layout_marginStart="28dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="28dp"
        android:hint="Sum will appear here"
        android:inputType="none"
        android:focusable="false"
        android:clickable="false"
        android:cursorVisible="false"
        android:padding="10dp"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintTop_toBottomOf="@id/tvResult"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>




AndroidManifest.xml




<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="Addition of Two Numbers"
        android:supportsRtl="true"
        android:theme="@style/Theme.Addition_of_two_numbers">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>

    </application>

</manifest>


colors.xml





<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="white">#FFFFFF</color>
    <color name="black">#000000</color>
    <color name="accent_blue">#2196F3</color>
</resources>





```

Output:



<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/b74e7ec8-52a9-4028-8e01-c4d448996499" />



RESULT
Thus, the Android application for adding two integer numbers was successfully designed and implemented using Android Studio and Java. The application accepts user inputs, performs the addition operation, and displays the calculated result successfully.
