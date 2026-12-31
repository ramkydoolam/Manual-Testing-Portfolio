# Smart QR Scanner: Test Report

## QR Scanner Testing

| Test Case ID | Test Description | Test Steps | Expected Result | Actual Result | Status | Priority |
|---|---|---|---|---|---|---|
| TC_01 | Verify that permission is requested when scanning a QR code from media. | 1. Launch the app<br>2. Open the QR code scanner<br>3. Choose to scan from Gallery/Media<br>4. Check for a permission prompt | The app requests the necessary permission before accessing media. | Media is accessed without any permission prompt. | Fail | Low |
| TC_02 | OK button does not work after a QR code is detected. | 1. Launch the app<br>2. Open the QR code scanner<br>3. Scan a valid QR code<br>4. Wait for detection<br>5. Tap OK | OK confirms the action (opens the link, closes the popup or navigates). | OK does not respond and nothing happens. | Fail | High |
| TC_03 | App crashes when scanning a QR code from the gallery. | 1. Launch the app<br>2. Open the QR code scanner<br>3. Choose to scan from Gallery<br>4. Select an image with a valid QR code<br>5. Observe the app | The QR code is scanned and the result shown without crashing. | The app crashes. | Fail | Blocker |
| TC_04 | Detected QR codes do not redirect to their destination. | 1. Launch the app<br>2. Open the QR code scanner<br>3. Scan a QR code containing a URL (e.g., Google Maps)<br>4. Wait for detection<br>5. Check for redirection | The app redirects, or prompts to open the destination (e.g., Maps or browser). | Only the URL is displayed, with no redirection. | Fail | High |
| TC_05 | Saved QR image cannot be found although a success message is shown. | 1. Launch the app<br>2. Open the QR code generator<br>3. Generate a QR code<br>4. Tap Save<br>5. Confirm the success message<br>6. Search the gallery and file manager | The image is saved to an accessible location (e.g., Gallery or Downloads). | A success message appears, but the image cannot be found. | Fail | High |
