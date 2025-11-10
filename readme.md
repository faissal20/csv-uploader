# CSV Uploader

A lightweight, client-side CSV file uploader and viewer built with vanilla JavaScript. This project provides an intuitive interface for uploading CSV files and instantly previewing their contents in a formatted table.

## Features

- **File Validation**: Automatically validates uploaded files to ensure they are CSV format
- **File Size Limit**: Enforces a 5 MB file size limit to prevent performance issues
- **Live Preview**: Displays CSV data in a clean, formatted table immediately after file selection
- **File Type Detection**: Shows the detected file type in real-time
- **Client-Side Processing**: All CSV parsing happens in the browser using the FileReader API
- **Responsive Design**: Clean, minimal styling that works across different screen sizes

## Current Implementation

This is an **initial version** with client-side only functionality:
- CSV file parsing using JavaScript FileReader API
- Basic CSV parsing (comma-separated values)
- Table rendering with header row highlighting
- Form structure prepared for future backend integration

## Usage

1. Open `index.html` in a web browser
2. Click the file input to select a CSV file from your computer
3. The file type will be displayed immediately
4. The CSV content will be parsed and displayed in a table format
5. Click "Upload" button (currently configured for future backend endpoint at `/upload`)

## Technical Details

### File Structure
- `index.html` - Complete application (HTML, CSS, JavaScript)

### Key Validations
- File type validation (must be `.csv` or `text/csv` MIME type)
- File size validation (maximum 5 MB)
- Empty row filtering during parsing

### CSV Parsing Logic
- Splits file content by newlines
- Treats first row as headers (displayed in `<th>` elements)
- Subsequent rows displayed as data cells (`<td>` elements)
- Basic comma-separated parsing

## Future Enhancements

This project is planned to be enhanced with:
- **Backend Integration**: Server-side processing and storage
- **Advanced CSV Parsing**: Handle quoted fields, escaped commas, and complex CSV formats
- **Data Validation**: Column-specific validation rules
- **Database Storage**: Persist uploaded CSV data
- **Export Functionality**: Download processed data
- **Batch Processing**: Handle multiple file uploads
- **User Authentication**: Secure access control
- **API Endpoints**: RESTful API for CSV operations
- **Error Handling**: More robust error messages and recovery

## Known Limitations

- Basic CSV parsing (doesn't handle quoted fields with commas)
- No server-side processing (form action `/upload` not yet implemented)
- Limited error handling
- No data persistence
- Single file upload only

## Getting Started

Simply open `index.html` in any modern web browser. No build process or dependencies required for the current version.

## Browser Compatibility

Works in all modern browsers that support:
- FileReader API
- ES6 JavaScript
- HTML5

## License

[Add your license here]

## Version

**v0.1.0** - Initial client-side implementation

---

*Note: This is a work-in-progress project. Backend functionality and deployment are planned for future releases.*