### Authorize GSpread Library To Access Google Sheets
1. Create a Service Account Credentials On Google Cloud Console Using Below Steps. <br>
[Steps to Create Service Account Credentials](https://github.com/ashish-greycube/help/wiki/Reftek-Sheet-Integration-Setup-Steps#google-service-api-configuration-for-formation)

2. Use above credentials as described here to open google sheets. <br> 
[Steps to Use Credentials To Authorize and Open Sheets](https://docs.gspread.org/en/latest/oauth2.html#for-bots-using-service-account)

### Formatting
Here’s an example of basic formatting.
```
worksheet.format("A2:B2", {
    "backgroundColor": {
      "red": 0.0,
      "green": 0.0,
      "blue": 0.0
    },
    "horizontalAlignment": "CENTER",
    "textFormat": {
      "foregroundColor": {
        "red": 1.0,
        "green": 1.0,
        "blue": 1.0
      },
      "fontSize": 12,
      "bold": True
    }
})
```

Here's the link of how to write CSS For Formatting: [JSON representation of CSS](https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets/cells#cellformat)

For advance formatting like,
1. Setting Row Heights and Column Widths
2. Working with Right-to-Left Language Alphabets
3. Conditional Format Rules
4. Batch Update<br>
Use advance formatting library [gspread_formatting](https://github.com/robin900/gspread-formatting?tab=readme-ov-file#gspread-formatting) 