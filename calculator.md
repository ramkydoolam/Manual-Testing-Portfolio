# Smart Calculator App: Test Report

## Round 1 Testing

| Test Case ID | Test Description | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC_001 | Verify that multiple decimal values can be entered and calculated. | 1. Enter an expression with decimal values (e.g., 12.34 + 56.78)<br>2. Tap = | Multiple decimal values are accepted and calculated correctly. | The app does not accept more than one decimal value. | Fixed |
| TC_002 | Verify that percentage calculations are correct. | 1. Enter a percentage expression (e.g., 2%100)<br>2. Tap = | The percentage calculation returns the correct result. | The app displays an incorrect result. | Fixed |
| TC_004 | Verify that digits do not overlap when a long input is entered. | 1. Enter a long number<br>2. Observe the display | Digits align properly without overlapping. | Digits overlap, making the text unreadable. | Fixed |
| TC_005 | Verify that long numbers are displayed exactly as entered. | 1. Enter a number longer than 15 digits<br>2. Observe the display | The value is displayed exactly as entered. | After 15 digits, the remaining digits are shown as zeros. | Fixed |
| TC_006 | Verify that the previous result is cleared when a new value is entered after a calculation. | 1. Perform a calculation (e.g., 5 + 5)<br>2. Tap =<br>3. Without clearing the result, enter a new number<br>4. Observe the input field | The previous result is cleared automatically and the new value is not appended to it. | The new value is appended to the previous result. | Fixed |
| TC_007 | Verify that a cursor is available to edit within the entered value. | 1. Enter a numeric value<br>2. Tap within the value<br>3. Check that a cursor appears at that position<br>4. Move the cursor and edit the number | A cursor appears where the user taps and the value can be edited at any position. | No cursor is available. | Fixed |
| TC_008 | Verify that long input does not wrap to multiple lines. | 1. Enter a long expression<br>2. Observe the input field | Long input stays on a single line. | Input wraps onto multiple lines. | Fixed |
| TC_009 | Verify behaviour when the dot (.) is tapped without a leading number. | 1. Tap the dot (.) without entering a number first<br>2. Observe the display | A 0 is added before the dot (e.g., .2 is shown as 0.2). | A 0 is shown before the dot (e.g., 0.2). | Fixed |

## Round 1 Observations

| S.No | Observation | Status |
|---|---|---|
| 1 | Add a history of recent calculations. | Done |
| 2 | Increase the font size for readability. | Done |
| 3 | Show calculations at the bottom instead of the top-left corner. | Done |
| 4 | Use commas as thousands separators. | Done |
| 5 | Highlight the total for better visibility. | Done |
| 6 | Keep input on one line instead of wrapping. | Done |

## Round 2 Testing

| Test Case ID | Test Description | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC_001 | Input overlaps the unit symbols. | 1. Open a conversion module<br>2. Enter a long value<br>3. Observe the input and unit symbol | Input does not overlap the unit symbol. | Input overlaps the unit symbol. | Fixed |
| TC_005 | The clear button enters the clear symbol as input instead of clearing. | 1. Enter a value<br>2. Tap the clear button<br>3. Observe the input field | Input is cleared one character at a time. | The clear icon is entered as input. | Fixed |
| TC_006 | The AC button enters “AC” as input instead of clearing all. | 1. Enter a value<br>2. Tap AC<br>3. Observe the input field | The entire input is cleared. | “AC” is entered as input. | Fixed |
| TC_007 | The clear option does not remove the entered input. | 1. Enter a value<br>2. Tap the clear option<br>3. Observe the input field | Input is cleared one character at a time. | The app does not respond. | Fixed |

## Round 2 Observations

| S.No | Observation | Status |
|---|---|---|
| 1 | Show full unit names instead of abbreviations so everyone can understand them. | Not done |
| 2 | Remove the lines in the history section. | Not done |
| 3 | Use only one of AC or C. | Not done |

## Round 3 Testing

| Test Case ID | Test Description | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC_001 | App crashes during age calculation for future dates (2085 onwards). | 1. Open Age Conversion<br>2. Enter a date of birth<br>3. Select a date in 2085 or later<br>4. Tap Calculate | A validation message is shown (e.g., “Future date not allowed”), or the age is calculated without crashing. | The app crashes when a date in 2085 or later is selected. | Fail |
| TC_002 | Keyboard focus highlighting is inconsistent in Numeral Conversion. | 1. Open Numeral Conversion<br>2. Tap the input field<br>3. Tap the output field<br>4. Observe the highlighting | Only the active input field is highlighted, consistently. | Highlighting is inconsistent or incorrect. | Fail |
| TC_003 | The output field can be highlighted and edited like an input field. | 1. Open any conversion module<br>2. Switch highlighting between the input and output fields<br>3. Try to edit the fields | Only the input field can be highlighted and edited; the output field is read-only. | Both fields can be highlighted, and the output field behaves like an input. | Fail |
| TC_004 | BMI result does not update when units are changed. | 1. Open the BMI Calculator<br>2. Enter height and weight<br>3. Change units (e.g., kg to lbs, cm to inches) | The BMI value updates to match the selected units. | The result does not change. | Fail |
| TC_005 | Time conversion shows a constant value (142857142587) after the result. | 1. Open Time Conversion<br>2. Enter any value<br>3. Convert between units | The correct converted value is displayed. | The constant value 142857142587 is displayed. | Fail |
| TC_006 | Some time unit conversions are incorrect. | 1. Open Time Conversion<br>2. Convert between different units (sec, min, hr, etc.) | All time unit conversions are correct. | Some conversions are incorrect or do not work. | Fail |
| TC_007 | All Clear (AC) does not work properly in the Discount Calculator. | 1. Open the Discount Calculator<br>2. Enter values<br>3. Tap AC | All input and output fields are cleared. | Values are not fully cleared. | Fail |
| TC_008 | Final price is not shown when the discount is entered before the original price. | 1. Open the Discount Calculator<br>2. Enter the discount first<br>3. Enter the original price | The final price is calculated and the user can continue calculating. | The final price is not shown and the calculation cannot be continued. | Fail |
| TC_009 | Values can be entered in any field, including final price, which breaks the discount logic. | 1. Open the Discount Calculator<br>2. Move the highlight to the final price field<br>3. Enter a value | Only valid input fields accept data and the discount logic works. | Any field accepts input and the discount logic fails. | Fail |
| TC_010 | BMI conversion shows incorrect unit types. | 1. Open the BMI Calculator<br>2. Check the units available for height and weight | Only valid units are shown (height: cm, m, inches; weight: kg, lbs). | Incorrect or invalid units are shown. | Fail |
| TC_011 | Keyboard type follows the output unit instead of the input unit. | 1. Open a conversion module (e.g., Numeral)<br>2. Select an input unit<br>3. Select a different output unit<br>4. Tap the input field<br>5. Observe the keyboard | The keyboard matches the selected input unit. | The keyboard matches the output unit, giving the wrong keyboard for input. | Fail |
| TC_012 | Verify binary to hexadecimal conversion. | 1. Open Numeral Conversion<br>2. Select Binary as input<br>3. Select Hexadecimal as output<br>4. Enter a valid binary value<br>5. Tap Convert and observe the result | The binary input is converted correctly to hexadecimal. | The app performs no conversion. | Fail |
| TC_013 | Verify binary to octal conversion. | 1. Open Numeral Conversion<br>2. Select Binary as input<br>3. Select Octal as output<br>4. Enter a valid binary value<br>5. Tap Convert and observe the result | The binary input is converted correctly to octal. | The app performs no conversion. | Fail |
| TC_014 | Verify binary to decimal conversion. | 1. Open Numeral Conversion<br>2. Select Binary as input<br>3. Select Decimal as output<br>4. Enter a valid binary value<br>5. Tap Convert and observe the result | The binary input is converted correctly to decimal. | The app performs no conversion. | Fail |
| TC_015 | Back button sometimes needs two or three taps. | 1. Open a conversion module<br>2. Go to another screen<br>3. Tap Back once<br>4. Repeat several times | A single tap navigates back. | The button sometimes does not respond. | Fail |
| TC_016 | Verify octal to binary conversion. | 1. Open Numeral Conversion<br>2. Select Octal as input<br>3. Select Binary as output<br>4. Enter a valid octal value<br>5. Tap Convert and observe the result | The octal input is converted correctly to binary. | The app performs no conversion. | Fail |
| TC_017 | Verify octal to decimal conversion. | 1. Open Numeral Conversion<br>2. Select Octal as input<br>3. Select Decimal as output<br>4. Enter a valid octal value<br>5. Tap Convert and observe the result | The octal input is converted correctly to decimal. | The app performs no conversion. | Fail |
| TC_018 | Verify octal to hexadecimal conversion. | 1. Open Numeral Conversion<br>2. Select Octal as input<br>3. Select Hexadecimal as output<br>4. Enter a valid octal value<br>5. Tap Convert and observe the result | The octal input is converted correctly to hexadecimal. | The app performs no conversion. | Fail |
| TC_019 | Verify the UI in device Dark Mode. | 1. Set the device to Dark Mode<br>2. Open the app and observe the UI | The app theme stays the same regardless of the device theme. | The UI is not displayed correctly in Dark Mode. | Fail |
| TC_020 | App is slow compared with other calculator apps. | 1. Perform any operation<br>2. Observe the response time | The app responds quickly with no noticeable lag. | The app is slower than comparable apps. | Fail |
| TC_021 | Verify that user input is formatted with comma separators. | 1. Enter a large number<br>2. Perform any operation<br>3. Compare the input and result formatting | Both input and results use comma separators according to global conventions. | Only results use commas; user input does not. | Fail |
| TC_022 | Verify that an error message is shown for invalid input. | 1. Enter an invalid expression (e.g., 5++6, \*/8, abc)<br>2. Tap = | A syntax or expression error message is shown. | No error message is shown. | Fail |
