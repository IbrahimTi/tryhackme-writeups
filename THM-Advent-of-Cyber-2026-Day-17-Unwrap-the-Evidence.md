# Digital Forensics Investigation Report
## TryHackMe – Advent of Cyber

<img width="1166" height="277" alt="Screenshot 2026-12-25 222746" src="https://github.com/user-attachments/assets/7bbc521d-d83f-4e40-9322-019b9f52725e" />

**Investigation Focus:** File Recovery, EXIF Metadata Analysis, and Hidden Data Extraction

---

## 1. Introduction

This investigation focused on examining suspicious image evidence provided during the TryHackMe Advent of Cyber tasks. The objective was to recover corrupted file information, identify the original image location using metadata, and extract hidden information embedded inside the image.

Several forensic tools and Linux commands were used to inspect the evidence, recover file signatures, analyze metadata, and extract a password-protected archive.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| `file` | Identify file types based on file content. |
| `xxd` | View file contents in hexadecimal format. |
| `hexedit` | Edit hexadecimal bytes to repair corrupted file signatures. |
| `exiftool` | Extract image metadata, timestamps, and GPS coordinates. |
| `strings` | Find readable text hidden inside files. |
| `binwalk` | Identify embedded files and archives. |
| `unzip` | Extract the hidden ZIP archive. |
| `cat` | Read the extracted text file. |
| Google Maps | Identify the geographical location using GPS coordinates. |

---

# 3. Task 2: Bringing the Evidence Back to Life

### 3.1 Objective

The objective was to identify and repair a corrupted image file by examining its magic bytes. File signatures are special byte sequences that help identify the actual file format.

### 3.2 Initial File Identification

First, the `file` command was used to identify the provided evidence.

**Command:**

```bash
file grid_dump
```

**Output:**

```text
grid_dump: data
```

The output indicated that the system could not recognize the file as a standard image. This suggested that the file header or magic bytes might have been corrupted.

<img width="940" height="412" alt="Screenshot 2026-12-25 224939" src="https://github.com/user-attachments/assets/d035c001-3c0f-4ac7-9c92-77d2c46f109a" />


### 3.3 Examining the Hexadecimal Data

The `xxd` command was used to inspect the first bytes of the file.

**Command:**

```bash
xxd grid_dump | head -2
```

**Output:**

```text
00000000: 0000 00e0 0010 4a46 4946 0001 0100 0000
00000010: 0000 0000 ffe1 0136 4578 6966 0000 4d4d
```
<img width="871" height="107" alt="image" src="https://github.com/user-attachments/assets/8ab4aecb-fc40-41fd-b953-87f8f88ddf48" />


The readable `JFIF` marker suggested that the file was originally a JPEG image. However, the initial bytes did not match the expected JPEG signature.

The standard JPEG magic bytes are:

```text
FF D8 FF
```
<img width="651" height="398" alt="Screenshot 2026-12-25 224720" src="https://github.com/user-attachments/assets/8282dabc-f13c-42ff-8cc6-afaedbb19817" />


In this evidence, the initial bytes had been modified.

### 3.4 Repairing the Magic Bytes

The `hexedit` utility was used to modify the corrupted bytes.

**Command:**

```bash
hexedit grid_dump
```

The corrupted initial bytes were replaced with the correct JPEG/JFIF header sequence:

```text
FF D8 FF E0 00 10
```

<img width="938" height="191" alt="Screenshot 2026-12-25 224954" src="https://github.com/user-attachments/assets/7d2587a7-22db-42ef-83b9-ddb538548fb2" />


The first three bytes represent the JPEG signature, while the following bytes identify the JFIF APP0 segment.

After editing, the changes were saved and the file was checked again.

**Verification command:**

```bash
file grid_dump
```

**Result:**

```text
JPEG image data, JFIF standard 1.01,
Exif Standard, baseline, precision 8,
1200x924, components 3
```

The file was successfully identified as a JPEG image after repairing its magic bytes.

<img width="307" height="175" alt="Screenshot 2026-12-25 225019" src="https://github.com/user-attachments/assets/5e2c1c67-37d2-47b5-b60a-58c317116174" />

<img width="837" height="633" alt="Screenshot 2026-12-25 225046" src="https://github.com/user-attachments/assets/cc4c7617-974d-492c-acd6-a4db9ab4586f" />



### 3.5 Findings

- Initial file identification: `data`
- Actual file type: JPEG image
- Recovered signature: `FF D8 FF E0 00 10`
- File dimensions: 1200 × 924 pixels

---

<img width="905" height="667" alt="Screenshot 2026-12-25 225158" src="https://github.com/user-attachments/assets/3d526953-650e-4f50-af97-b930e1b91eb6" />


# 4. Task 3: What the File Remembers

### 4.1 Objective

The objective was to examine the image's EXIF metadata to recover its original capture date and geographical location.

EXIF (Exchangeable Image File Format) metadata can contain information such as the original capture time, GPS coordinates, camera details, and image properties.

### 4.2 Extracting Image Metadata

The `exiftool` utility was used to inspect the metadata stored inside the recovered JPEG image.

**Command:**

```bash
exiftool grid_dump
```

Important information from the output:

```text
File Type             : JPEG
Date/Time Original    : 2026:12:15 03:47:22
GPS Latitude Ref      : North
GPS Longitude Ref     : West
GPS Latitude          : 51 deg 30' 26.64" N
GPS Longitude         : 0 deg 7' 40.08" W
GPS Position          : 51 deg 30' 26.64" N, 0 deg 7' 40.08" W
Image Width           : 1200
Image Height          : 924
```

The `Date/Time Original` field provided the original capture timestamp, while the GPS fields contained the geographical coordinates.

<img width="736" height="801" alt="Screenshot 2026-12-25 225318" src="https://github.com/user-attachments/assets/758a5bfb-8984-4e64-890d-ca88bb1c207a" />


### 4.3 Extracting Specific Metadata

To retrieve the original capture time and GPS position directly, the following command was used:

```bash
exiftool -DateTimeOriginal -GPSPosition grid_dump
```
<img width="816" height="90" alt="Screenshot 2026-12-25 225455" src="https://github.com/user-attachments/assets/a4aacd57-aeec-4119-9049-42142e81e391" />


To obtain the GPS coordinates in decimal format, the following command was used:

```bash
exiftool -c "%.6f" -GPSPosition grid_dump
```

**Output:**

```text
GPS Position : 51.507400 N, 0.127800 W
```

<img width="750" height="45" alt="Screenshot 2026-12-25 225802" src="https://github.com/user-attachments/assets/1fbd380b-add8-443a-9a11-568656958fab" />


### 4.4 Understanding GPS Coordinates and Negative Values

GPS coordinates consist of latitude and longitude.

- Latitude indicates a location north or south of the Equator.
- Longitude indicates a location east or west of the Prime Meridian (Greenwich).

The coordinate directions follow these standard numerical conventions:

| Direction | Sign |
|---|---|
| North (N) | Positive (+) |
| South (S) | Negative (-) |
| East (E) | Positive (+) |
| West (W) | Negative (-) |

The extracted coordinates were:

```text
51.507400 N, 0.127800 W
```

The latitude was positive because the location was north of the Equator.

The longitude was marked with `W`, meaning west of the Prime Meridian. Therefore, its numerical value had to be negative.

The correct decimal coordinate format was:

```text
51.507400, -0.127800
```

**Why is the minus sign necessary?**

Longitude is measured from the Prime Meridian. Locations east of it use positive longitude values, while locations west of it use negative longitude values.

Therefore:

- `0.127800 E` becomes `+0.127800`.
- `0.127800 W` becomes `-0.127800`.

The same rule applies to latitude: North is positive and South is negative.

### 4.5 Identifying the Location Using Google Maps

After converting the coordinates into decimal format, Google Maps was used to identify the geographical location.

**Procedure:**

1. Open Google Maps.
2. Copy the decimal coordinates.
3. Paste the coordinates into the search bar.
4. Press Enter to locate the position on the map.

**Coordinates entered:**

```text
51.507400, -0.127800
```

The coordinates pointed to London, United Kingdom.

<img width="561" height="823" alt="Screenshot 2026-12-25 225747" src="https://github.com/user-attachments/assets/58444097-640b-4290-88fd-70ed7cd4a058" />


### 4.6 Findings

| Information | Extracted Result |
|---|---|
| Original Capture Date | 2026-12-15 |
| Original Capture Time | 03:47:22 |
| Latitude | 51.507400 N |
| Longitude | 0.127800 W |
| Decimal Coordinates | 51.507400, -0.127800 |
| Identified Location | London, United Kingdom |

The investigation demonstrated how image metadata can reveal the original capture time and geographical location.

---

# 5. Task 4: The Bandits' Hidden Stash

### 5.1 Objective

The objective was to investigate the image for hidden text and embedded files, recover a password-protected archive, and identify information left behind by the GET Bandits.

### 5.2 Finding Hidden Text Using Strings

The `strings` command was used to scan the image for readable text.

**Command:**

```bash
strings grid_dump
```

**Relevant output:**

```text
GETBandits note: vault key is bl4ck0ut
```
<img width="452" height="78" alt="Screenshot 2026-12-25 230046" src="https://github.com/user-attachments/assets/b1099637-3399-43f9-8c78-59dfe1f2ebc1" />


The output revealed a hidden note containing a password.

**Recovered password:**

```text
bl4ck0ut
```

This password was required to access the encrypted archive embedded inside the image.

### 5.3 Identifying the Embedded File Using Binwalk

The `binwalk` tool was used to scan the image for embedded file signatures.

**Command:**

```bash
binwalk grid_dump
```

**Output:**

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
30            0x1E            TIFF image data, big-endian
600587        0x92A0B          Zip archive data, encrypted at least v2.0 to extract,
                              compressed size: 86, uncompressed size: 75,
                              name: orders.txt
600837        0x92B05          End of Zip archive, footer length: 22
```

<img width="908" height="261" alt="Screenshot 2026-12-25 230107" src="https://github.com/user-attachments/assets/54e94066-3549-4c8f-a5a3-67352f2f6b15" />


The output confirmed that the image contained an embedded ZIP archive.

Important observations:

- The first entry identified the original JPEG image.
- The TIFF entry was part of the image's metadata.
- The ZIP archive was detected at decimal offset `600587`.
- The archive was encrypted and contained a file named `orders.txt`.

The hidden file type was identified as a ZIP archive, based on the `binwalk` description.

**[Insert Screenshot 8: Binwalk scan results]**

### 5.4 Extracting the Password-Protected Archive

The password discovered using `strings` was supplied to the `unzip` command.

**Command:**

```bash
unzip -P bl4ck0ut grid_dump
```

**Output:**

```text
Archive:  grid_dump
warning [grid_dump]:  600587 extra bytes at beginning or within zipfile
(attempting to process anyway)
inflating: orders.txt
```

<img width="767" height="135" alt="Screenshot 2026-12-25 230148" src="https://github.com/user-attachments/assets/f6e3dfc4-af76-4f0f-a07c-f8cb2ebc9a37" />


The archive was successfully extracted, and the file `orders.txt` became available.

The warning appeared because the ZIP archive was embedded inside the JPEG image, meaning additional image data existed before the archive.

### 5.5 Reading the Recovered Note

The `cat` command was used to read the extracted text file.

**Command:**

```bash
cat orders.txt
```

**Recovered content:**

```text
GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```
<img width="786" height="75" alt="Screenshot 2026-12-25 230216" src="https://github.com/user-attachments/assets/cab9099f-5463-4216-a27e-454d2c2211ec" />


The recovered note revealed two important pieces of information:

1. The GET Bandits' Command and Control (C2) server IP address was `10.10.13.37`.
2. The grid lockout must be disabled to restore power.


### 5.6 Findings

| Information | Result |
|---|---|
| Hidden Password | `bl4ck0ut` |
| Embedded File Type | ZIP archive |
| Extracted File | `orders.txt` |
| C2 Server IP | `10.10.13.37` |
| Required Action | Disable grid lockout |

---

# 6. Final Answers

| Task | Question | Answer |
|---|---|---|
| Task 2 | Initial file type reported by `file` | `data` |
| Task 2 | Actual file type | JPEG |
| Task 2 | Recovered magic byte sequence | `FF D8 FF E0 00 10` |
| Task 3 | Original capture date and time | `2026-12-15 03:47:22` |
| Task 3 | GPS coordinates | `51.507400 N, 0.127800 W` |
| Task 3 | Identified location | London, United Kingdom |
| Task 4 | Hidden password | `bl4ck0ut` |
| Task 4 | Hidden archive type | ZIP archive |
| Task 4 | GET Bandits C2 server IP | `10.10.13.37` |
| Task 4 | What must be disabled? | Grid lockout |

---
<img width="707" height="701" alt="Screenshot 2026-12-25 230348" src="https://github.com/user-attachments/assets/9192feb4-337d-4d85-ad03-74ec8a3e1b0e" />


# 7. Conclusion

Throughout this investigation, multiple digital forensic techniques were used to recover and analyze suspicious image evidence.

The corrupted JPEG image was successfully repaired by restoring its magic bytes. EXIF metadata analysis revealed the original capture timestamp and GPS coordinates, which helped identify London, United Kingdom, as the image's location.

Further investigation using `strings` and `binwalk` revealed an encrypted ZIP archive hidden inside the image. The password was recovered from readable text within the image, allowing the archive to be extracted successfully.

Finally, the recovered note disclosed the GET Bandits' C2 server IP address and indicated that grid lockout must be disabled to restore power.

This investigation demonstrated the importance of examining file contents, metadata, and embedded data rather than relying only on file extensions or visible information.

**End of Report**
