identify or exiftool can be used to get metadata from an image

## Key Metadata Fields and Their Differences

**Note**: Field names with prefixes like `exif:`, `tiff:`, `xmp:`, `date:` are from `identify -verbose`. Field names without prefixes (like `Make`, `Create Date`) are from `exiftool`.

### Date/Time Fields

When looking for when an image was created, there are multiple date fields that can be confusing:

**File System Dates** (when the file itself was created/modified on disk):
- `date:create` (identify) / `File Inode Change Date/Time` (exiftool) - When the file was created on the filesystem
- `date:modify` (identify) / `File Modification Date/Time` (exiftool) - When the file was last modified on disk
- `date:timestamp` (identify) / `File Access Date/Time` (exiftool) - When the file was last accessed

**Image Creation Dates** (when the photo was actually taken):
- `exif:DateTimeDigitized` (identify) / `Create Date` (exiftool) - The date/time the image was digitized/created by the camera
- `exif:DateTimeOriginal` (identify) - The original date/time the photo was taken (if different from digitized)
- `exif:DateTime` (identify) - The date/time the EXIF data was last modified

**Important**: For "when was the image created" questions, use `exif:DateTimeDigitized` (identify) or `Create Date` (exiftool) - these represent when the camera actually captured the photo, not when the file was saved to disk.

### Dimension Fields

Image dimensions appear in multiple places, and they can differ:

**Actual Image Dimensions** (the full resolution photo):
- `tiff:ImageWidth` / `tiff:ImageLength` (identify) - The actual pixel dimensions of the image (width x height)
- `xmp:PixelXDimension` / `xmp:PixelYDimension` (identify) - XMP metadata dimensions (usually matches actual)
- `Exif Image Width` / `Exif Image Height` (exiftool) - EXIF dimensions (usually matches actual)
- Look for the largest dimensions, typically in the format "1620x1080"

**Display/Thumbnail Dimensions** (may be smaller):
- `Geometry` / `Resolution` (identify) - May show display dimensions or thumbnail size
- `Image Width` / `Image Height` (exiftool) - Can sometimes refer to a thumbnail or preview size
- `Image Size` (exiftool) - Often shows the actual dimensions, but verify against EXIF fields

**Important**: Always check multiple dimension fields. The actual photo dimensions are usually in `tiff:ImageWidth`/`ImageLength` (identify) or `Exif Image Width`/`Height` (exiftool). If you see conflicting values, the larger dimensions are typically the actual image size.

### Camera Information Fields

- `exif:Make` (identify) / `Make` (exiftool) - The camera manufacturer
- `exif:Model` (identify) / `Camera Model Name` (exiftool) - The specific camera model

### Exposure Information

- `exif:ExposureTime` (identify) / `Exposure Time` (exiftool) - The shutter speed/exposure time, typically in format like "1/640"

### GPS/Location Fields

- `exif:GPSLatitude` (identify) / `GPS Latitude` (exiftool) - Latitude coordinates
- `exif:GPSLatitudeRef` (identify) / `GPS Latitude Ref` (exiftool) - North or South
- `exif:GPSLongitude` (identify) / `GPS Longitude` (exiftool) - Longitude coordinates  
- `exif:GPSLongitudeRef` (identify) / `GPS Longitude Ref` (exiftool) - East or West
- `GPS Position` (exiftool) - Combined format

**Note**: GPS coordinates may be in degrees/minutes/seconds format (e.g., "39 deg 52' 30.00" N") or fractional degrees. Both formats are acceptable.

### Date Format Interpretation

**identify** displays dates in ISO 8601 format with timezone: `2025-11-10T16:46:00+00:00`

**exiftool** displays EXIF dates in format: `2015:05:15 02:14:22` (YYYY:MM:DD HH:MM:SS)

When rounding down to the nearest minute, simply truncate the seconds portion. For example:
- `2015:05:15 02:14:22` → `2015:05:15 02:14`
- `2025-11-10T16:46:00+00:00` → `2025-11-10T16:46:00+00:00` (already at minute precision)

### GPS Coordinate Format Interpretation

**identify** displays GPS coordinates as fractions: `exif:GPSLatitude: 39/1,52/1,30/1`

This format represents degrees/minutes/seconds as fractions:
- `39/1` = 39 degrees
- `52/1` = 52 minutes  
- `30/1` = 30 seconds

So `39/1,52/1,30/1` means 39° 52' 30" (39 degrees, 52 minutes, 30 seconds).

**exiftool** displays GPS coordinates in a more readable format: `39 deg 52' 30.00" N`

Both formats represent the same location. The fraction format from identify can be converted: divide each fraction (39/1 = 39, 52/1 = 52, 30/1 = 30).

### Extracting All Metadata

To view all metadata from an image:

**exiftool** - Display all metadata:
```bash
exiftool Meta.jpg
```

**identify** - Display all metadata (verbose mode):
```bash
identify -verbose Meta.jpg
```

### Extracting Specific Fields

You can extract just the fields you need:

**exiftool** - Extract specific fields:
```bash
exiftool -CreateDate Meta.jpg
exiftool -GPSPosition Meta.jpg
exiftool -Make -Model Meta.jpg
```

**identify** - Extract specific properties:
```bash
identify -format "%[exif:DateTimeDigitized]" Meta.jpg
identify -format "%[exif:Make] %[exif:Model]" Meta.jpg
```

### Common Pitfalls and Warnings

1. **Missing Metadata**: Not all images contain EXIF data. Social media platforms, image editors, and some cameras strip metadata. If fields are missing, the image may have been processed or shared through services that remove metadata.

2. **Conflicting Dimensions**: Always verify dimensions against multiple fields. The `Geometry` field in identify may show thumbnail dimensions, while `tiff:ImageWidth`/`ImageLength` shows actual dimensions.

3. **Date Confusion**: File system dates (`date:create`, `date:modify`) are NOT the same as when the photo was taken. Always use `exif:DateTimeDigitized` or `Create Date` for photo creation time.

4. **GPS Format Variations**: GPS coordinates may appear in different formats between tools. The fraction format from identify (`39/1,52/1,30/1`) is equivalent to the degrees/minutes/seconds format from exiftool (`39 deg 52' 30.00"`).

5. **Orientation**: Some images may have an `Orientation` tag that indicates the image should be rotated. The dimensions reported are for the stored orientation, not necessarily the display orientation.
