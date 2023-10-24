# Installing Nyarkoa Payload Controller Board Definition Package In Arduino IDE

## Maintainer

- Name: Eric Obeng (Profesir) @ Erictronics Systems
- Website: [Erictronics Systems](https://www.erictronics.com/)
- Email: [Contact Us](mailto:cansatgh@gmail.com)

### Package Information

#### To add the Nyarkoa Payload Controller Board definition to your Arduino IDE, perform the following

1. **Open Arduino IDE**: Start by opening the Arduino IDE on your computer.

2. **Go to Preferences**:
   - On Windows, go to `File > Preferences`.
   - On macOS, go to `Arduino > Preferences`.
   - On Linux, go to `File > Preferences`.

3. **Additional Boards Manager URLs**:
   - In the Preferences dialog, find the "Additional Boards Manager URLs" field.
   - Enter the URL: `https://github.com/CanSATGH/NyarkoadPayloadController/blob/master/Nyarkoa-Payload-0.0.1.zip?raw=true`

4. **Click OK** to save the preferences.

5. **Open Boards Manager**:
   - Go to `Tools > Board > Boards Manager`.

6. **Search for and Install the Board Support Package**:
   - In the Boards Manager, type: `Nyarkoa CanSAT Boards` in the search bar.
   - Click on the board package and click the "Install" button.

7. **Wait for Installation**: The Arduino IDE will download and install the board support package. This may take a few minutes, depending on the package's size.

8. **Select the New Board**:
   - After installation, go back to `Tools > Board`, and you should see the newly added board in the list.
   - Select the board you want to use.

9. **Select the Correct Port**:
   - Ensure that you've selected the correct COM port or device that your board is connected to. This can usually be done from the `Tools > Port` menu.

10. **Upload Code**:
    - Write your code or open an example sketch.
    - Click the "Upload" button to upload your code to the new board.

That's it! You've successfully added and configured `Nyarkoa CanSAT Boards` in the Arduino IDE. You can now program and upload code to `Nyarkoa CanSAT Boards`.

- [Download Nyarkoa Payload Controller Boards Definition Url](https://github.com/CanSATGH/NyarkoadPayloadController/blob/master/Nyarkoa-Payload-0.0.1.zip?raw=true)

#### Help

- [Online Documentation](https://github.com/CanSATGH/NyarkoadPayloadController/blob/master/README.md)

## Trusted Package: Yes
