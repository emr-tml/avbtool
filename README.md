# avbtool
<img width="128" height="128" alt="icon" src="https://github.com/user-attachments/assets/3ba6ad6f-874d-412d-8d16-4cc172d1abe9" />




avbtool is a Python-based standalone Linux command-line utility used in Android to create, sign, inspect, and verify Android Verified Boot (AVB) images.


Since it is packaged as a single binary using PyInstaller, you don't need Python or any pip dependencies installed. Just make the file executable using chmod +x avbtool and run it.



Features:

• Create vbmeta Images: Generates top-level vbmeta.img files with cryptographic signatures, public keys, and rollback protection data.

• Sign & Patch Partitions: Appends hash footers (for boot, init_boot, dtbo, recovery) and hashtree footers (for system, vendor, product) to verify partition integrity.

• Inspect & Verify: Reads image metadata, extracts public keys, and validates signature chains before flashing.

• Manage AVB Footers: Allows stripping existing footers, calculating sizes, or disabling verification flags (--flags 2) when needed.



Check the SHA256 with "sha256sum" before using it.
SHA256: 4b02e35af1bff3a5e302e452869aa3e63bb06aae2d2d755cc2aae2778a48f33c  avbtool

Source Code: https://android.googlesource.com/platform/external/avb/+/master/avbtool.py
