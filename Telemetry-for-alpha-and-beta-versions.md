Overview
The Kea plug-in has the capability, in its alpha and beta stages, to transmit basic user and usage information to the developer of the plugin to enable communication with users and support further development.

Data transmitted
This is a list of the data transmitted back in the current version:
- Action (chat request, apply script changes, redo, undo)
- Duration of the action in milliseconds
- AI platform and model name
- De-identified login hash
- User domain name (as an approximation of the company name) or, if the machine domain is equal to the machine name, a de-identified hash of the machine name or the MAC address
- Language (representing C# for Rhino 7 or 8, IronPython, Python 3)
- ID for the chat, based on the timestamp of when it started
- Info supplied by Azure: city, state, country

The messages and any information about the script themselves (such as the code) are not transmitted.