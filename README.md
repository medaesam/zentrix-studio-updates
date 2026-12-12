# Zentrix Studio — updates

Signed update packages for the Zentrix Studio extension (Premiere Pro / After Effects).
The extension reads `latest.json` through the Zentrix server, checks the ECDSA signature against the
Zentrix release key built into the extension, checks SHA-256 and size, then installs the zip.
Unsigned or modified files are refused.
