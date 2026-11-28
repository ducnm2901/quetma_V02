# Quet ma V03 – Android / iOS compatibility
Deploy both HTML files on HTTPS. Main entry: index.html (includes Quagga2 Codabar and OCR fallback from original). Scanner.html retains its original feature set.
Changes: rear camera preference, progressive camera constraints fallback, independent ZXing primary decoder, optional native crop decoder, 12 FPS, 720p preferred, serialized camera cleanup, camera switching and resize fixes.
Test on Android Chrome and iOS Safari with camera permission enabled; test QR, EAN-13, Code 128, Codabar (index.html), switching, background/foreground and image upload. Physical-device testing has not been performed.
