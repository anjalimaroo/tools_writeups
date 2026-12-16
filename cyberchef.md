
Hello friends, This walkthrough provides a step-by-step guide on using the tool “CyberChef”, covering its core features and practical use cases, along with real-world examples, key commands, and insights to enhance understanding and effective implementation



## Introduction
- CyberChef is a simple, intuitive web-based application designed to help with various “cyber” operation tasks within your web browser
- It is a toolbox of different tools designed to do a specific task.
- These tasks range from simple encodings like XOR or Base64 to complex operations like AES encryption or RSA decryption
- Here, series of operations executed in order.



## How to access the tool
- ***Method 1: Online access<br>***
  click " https://gchq.github.io/CyberChef  " to open CyberChef directly in your web browser
- ***Method 2 : Offline<br>***
  download the latest and stable release file from "https://github.com/gchq/CyberChef/releases" in both windows and linux.



## Navigating the interface
CyberChef consists of four areas: Operations, Recipe, Input, Output<br>
- Operation area:
  - This contains categorized list of all the operations CyberChef is equipped to perform
  - It offers users convenient access to various capabilities and search feature to locate specific operations quickly, enhancing their efficiency and productivity.
  - you can directly check how the operations work by hovering on the specific operation. This should give you a sample or a description and a link to Wikipedia
  - some operations are:

<div class="tech-table-wrapper">
<table class="tech-table">
<thead>
<tr>
<th>Operation</th>
<th>Description</th>
<th>Examples</th>
</tr>
</thead>
<tbody>
<tr>
<td>From Morse Code</td>
<td>Translates Morse Code into (upper case) alphanumeric characters.</td>
<td><code>- .... .-. . .- - ...</code> becomes <code>THREATS</code> when used with default parameters.</td>
</tr>
<tr>
<td>URL Encode</td>
<td>Encodes problematic characters into percent-encoding, a format supported by URIs/URLs.</td>
<td><code>https://tryhackme.com/r/room/cyberchefbasics</code> becomes <code>https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics</code> when used with the parameter "Encode all special chars".</td>
</tr>
<tr>
<td>To Base64</td>
<td>This operation encodes raw data into an ASCII Base64 string.</td>
<td><code>This is fun!</code> becomes <code>VGhpcyBpcyBmdW4h</code>.</td>
</tr>
<tr>
<td>To Hex</td>
<td>Converts the input string to hexadecimal bytes separated by the specified delimiter.</td>
<td><code>This Hex conversion is awesome!</code> becomes <code>54 68 69 73 20 48 65 78 20 63 6f 6e 76 65 72 73 69 6f 6e 20 69 73 20 61 77 65 73 6f 6d 65 21</code>.</td>
</tr>
<tr>
<td>To Decimal</td>
<td>Converts the input data to an ordinal integer array.</td>
<td><code>This Decimal conversion is awesome!</code> becomes <code>84 104 105 115 32 68 101 99 105 109 97 108 32 99 111 110 118 101 114 115 105 111 110 32 105 115 32 97 119 101 115 111 109 101 33</code>.</td>
</tr>
<tr>
<td>ROT13</td>
<td>A simple Caesar substitution cipher which rotates alphabet characters by the specified amount (default 13).</td>
<td><code>Digital Forensics and Incident Response</code> becomes <code>Qvtvgny Sberafvpf naq Vapvqrag Erfcbafr</code>.</td>
</tr>
</tbody>
</table>
</div>

<br>


- The recipe area:
  - It is considered as the heart of the tool.
  - We can select, arrange, and fine-tune operations to suit our needs.
  - Here, we can
    - take control and define each operation's arguments and options precisely and purposefully.
    - select and arrange specific operations and then define their respective arguments and options to customize their behaviour further.
    - drag the operations you want to use and specify arguments and options.
  - Features:
    - Save recipe: Allows the user to save selected operations.
    - Load recipe: Allows the user to load previously saved recipes.
    - Clear Recipe: Enable users to clear the chosen recipe
    - Bake option:
      - BAKE! button processes the data with the given recipe.
      - We can also tick the Auto Bake checkbox to automatically cook using the selected recipe without manually clicking BAKE! every time.
- Input area :
  - It provides a user-friendly space to input text or files by pasting, typing, or dragging them to perform operations.
  - Features:
    - Add a new input tab: This is where an additional tab is created for the user to use different values from the previous tab.
    - Open folder as input: This feature allows users to upload a whole folder as input value.
    - Open file as input: This feature allows the user to upload a file as its input value.
    - Clear input and output: This feature allows the user to clear any input values inserted and the corresponding output value.
    - Reset pane layout: This feature brings the tool's interface to its default window sizes.
- Output Area :
  - It showcases the data processing results
  - It presents the outcomes of any manipulations or transformations applied to the input data, allowing for a clear and intuitive display of the processed information.
  - Features:
    - Save output to file: to save the result into a .dat file.
    - Copy raw output to the clipboard: to copy raw output directly to their clipboard.
    - Replace input with output: to quickly overwrite the input data based on the operations' results.
    - Maximise output pane: To bring the tool's interface to its default window sizes.---



## Most commonly used operation categories
- Extractors:
  - extract any valid IPv4/6 address from any given input via Extract IP addresses
  - extracts any strings and characters of format anything@domain[.]com. via  Extract email addresses
  - Extract URLs which is the address used to access resources on the internet via Extract URLs
- Date and time:
  - Convert a UNIX timestamp (32-bit value representing the number of seconds since January 1, 1970 UTC) to a datetime string. 
  - For eg: To convert "Fri Sep 6 20:30:22 +04 2024" into a UNIX Timestamp, we will use the operations To UNIX Timestamp, where the result would be 1725654622. 
  - To convert it back to readable format, use From UNIX Timestamp.
- Data Format :
  - **Base(64, 85, 58, 62)** are known as base encodings which takes binary data (strings of 0s and 1s) and transforms it into a text-based representation using a specific set of ASCII characters.
    - From Base64 : decodes data from an ASCII Base64 string back into its raw format. Eg: “V2VsY29tZSB0byB0cnloYWNrbWUh” becomes “Welcome to tryhackme!”
    - From Base85 : Base85 is a notation for encoding arbitrary byte data and is more efficient than Base64. This operation decodes data from an ASCII string. Eg: “BOu!rD]j7BEbo7” becomes “hello world”
    - From Base58Base58 is a notation for encoding arbitrary byte data. It differs from Base64 by removing efficiently misread characters (i.e. l, I, 0, and O) to improve human readability. eg: AXLU7qR becomesThm58
    - To Base62: Base62 is a notation for encoding arbitrary byte data using a restricted set of symbols that humans can conveniently use and process by computers. The high number base results in shorter strings than with the decimal or hexadecimal system, Eg: “Thm62” becomes “6NiRkOY”
  - URL Decode
    - It converts URI/URL percent-encoded characters back to their raw values.
    - Eg: “https%3A%2F%2Fgchq%2Egithub%2Eio%2FCyberChef%2F” becomes “ https://gchq.github.io/CyberChef/ "---


## Practical Examples
- To convert <+oue+DGm>Ap%u7 to normal text,
  - copy “<+oue+DGm>Ap%u7” to input area
  - drag “From Base85” from Operations > Data format to recipe area
  - click “BAKE”
  - get “This is fun!” in output area
- To encode https://tryhackme.com/r/careers
  - copy “https://tryhackme.com/r/careers” to input area
  - drag “URL Encode” from Operations > Data format to recipe area
  - tick “encode all special chars” to get the output
- To find the datetime string for the Unix timestamp 1725151258
  - copy “1725151258 ” to input area
  - drag “From UNIX Timestamps” from “Operations > Date/Time format” to recipe area to get output in the output area
- To find hidden email address from a .txt file
  - Click “open file as input” icon in input area
  - choose the desired file from the dialog box
  - drag “extract email address” from “Operations > Extractors” to recipe area
  - hidden email addresses would appear in the output area
-  To see hidden IP addresses
  - drag “extract IP addresses” from “Operations > Extractors” to recipe area
  - Now inspect the test in output area for hidden IP addresses.
 
---


***That's all for this walkthrough. Keep exploring, keep experimenting, and never stop learning. Happy hacking!***
