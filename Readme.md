# IFSC Code Details Fetcher with Filtering

A comprehensive web-based tool to enhance Excel files by fetching bank details using IFSC codes from the Razorpay API, with advanced filtering capabilities.

## Features

- 📤 **Upload Excel Files**: Supports .xlsx and .xls formats
- 🏦 **Fetch Bank Details**: Automatically retrieves bank information using IFSC codes
- 🔍 **Advanced Filtering**: Filter data by any column with multiple operators
- 🗂️ **Column Management**: Add new bank detail columns or remove existing ones
- 📊 **Data Preview**: Real-time preview of your data before and after processing
- 💾 **Multiple Download Options**: Export full enhanced files or filtered results
- 🔒 **Client-Side Processing**: Your data never leaves your browser

## Added Bank Details Columns

The tool adds the following columns to your Excel file:
- `BANK` - Bank name
- `BRANCH` - Branch name
- `ADDRESS` - Full branch address
- `CONTACT` - Contact information
- `CITY` - City name
- `DISTRICT` - District name
- `STATE` - State name
- `RTGS` - RTGS availability (true/false)
- `BANKCODE` - Bank code

## How to Use

### Step 1: Upload Excel File
1. Click the "Choose File" button
2. Select your Excel file containing IFSC codes
3. The file will be loaded and displayed in the preview

### Step 2: Select IFSC Column
1. From the dropdown, select the column that contains your IFSC codes
2. The tool will identify the selected column for processing

### Step 3: Fetch Bank Details
1. Click the "Fetch Bank Details" button
2. The tool will call the Razorpay API for each IFSC code
3. Progress bar shows the fetching status
4. New bank detail columns are added to your data

### Step 4: Filter and Download
1. **Filter Data**: 
   - Select a column to filter by
   - Choose an operator (Contains, Equals, Starts With, Ends With)
   - Enter the filter value (e.g., "Delhi" for state column)
   - Click "Add Filter" and then "Apply Filters"
2. **Manage Columns** (Optional):
   - Check boxes next to columns you want to remove
   - Click "Remove Selected Columns" to delete them
3. **Download Results**:
   - Use "Download Enhanced File" for the complete dataset
   - Use "Download Filtered Data" for only the filtered results

## Filtering Capabilities

### Supported Operators
- **Contains**: Matches if cell contains the specified text
- **Equals**: Matches if cell exactly equals the specified text
- **Starts With**: Matches if cell starts with the specified text
- **Ends With**: Matches if cell ends with the specified text

### Multiple Filters
- Add multiple filters to narrow down your data
- All filters are applied with AND logic (all conditions must be true)
- Easily remove individual filters or clear all at once

## Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## Technical Details

### Dependencies
- [SheetJS (xlsx.js)](https://sheetjs.com/) - For Excel file processing
- [Razorpay IFSC API](https://ifsc.razorpay.com/) - For bank details lookup

### Data Flow
1. Excel file is read using SheetJS library
2. IFSC codes are extracted from the selected column
3. For each IFSC code, an API call is made to Razorpay
4. Bank details are appended as new columns
5. Data can be filtered by any column with various operators
6. Enhanced or filtered data is converted back to Excel format
7. File is downloaded to the user's device

### Privacy & Security
- ✅ All processing happens in your browser
- ✅ No data is sent to external servers (except Razorpay API)
- ✅ Your Excel files are never uploaded to any server
- ✅ Temporary data is cleared when you close the page

## API Reference

The tool uses the public Razorpay IFSC API: