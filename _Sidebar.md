<table>
<tr>
<td width="25%" valign="top">

### 🧩 Sidebar
- [Overview](#)
- [Installation](#)
- [Usage](#)
- [OS Detection Table](#)
- [License](#)

</td>
<td width="75%" valign="top">

### 🖥️ OS Detection Script

| Step | Command / Code | Description / Output |
|------|----------------|----------------------|
| 1 | `VAR DETECT_OS = cmd /c reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v ProductName \| find "ProductName" \| clip` | Detects the Windows Product Name and copies it to the Clipboard. |
| 2 | `STRING DETECT_OS` | Prints the copied OS information. |
| 3 | `IF_DETECT_OS_INCLUDES = "Windows"` → `STRING This is a Windows device` | Detects and prints if it’s a Windows system. |
| 4 | `IF_DETECT_OS_INCLUDES = "Linux"` → `STRING This is a Linux device` | Detects and prints if it’s a Linux system. |
| **Example Output** | `ProductName    REG_SZ    Windows 10 Home` | — |

</td>
</tr>
</table>
