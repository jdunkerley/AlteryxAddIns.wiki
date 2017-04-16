## v0.2 (7-Mar-2016): Cultures, Icons, and Random Numbers
- Update to Icons to be more in keeping with Alteryx built in tools
- Rename and restructure of tools and library
- PropertyGrid now has descriptions of configuration options
- New samples collection for release
- Culture Aware Parsing
  - Added culture support to DateTimeParser
  - Added string formatting tool to output formatted strings to the workflow
  - Added new culture aware NumberParser tool
- Hash Function Tool
  - Create various hash codes for strings
- Random Number
  - Generate random numbers
  - Supports seed value so can be repeatable
  - Support for different distributions (Uniform, Triangular, Normal and LogNormal) (based off Math.Net Numerics)

## v0.1.2 (1-Mar-2016): Changed registry key
- Following Adam Riley advice, use a different key to find Alteryx

## v0.1.1 (1-Mar-2016): Improved Install Script
- Added Uninstall.bat
- Enhanced Install.bat
  - Handles unblocking files which was causing issues
- DateTimeParser gains an icon

## v0.1 (29-Feb-2016): Initial Release Version
- Simple Install Script
- Integrated Property Grid UI for GUIs
  - Support for Input stream field names
- DateTimeInputTool
  - Generate a date (like Date tool)
  - Push either Date or DateTime
- DateTimeParserTool
  - Expose .Net based DateTime parsing to Alteryx
  - Allow for specific format or automatic format detection
- CircuitBreakerTool
  - Pass through data unless a second input receives data