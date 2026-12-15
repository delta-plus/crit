# CRIT  
  
Curl REPL Interface Tool  
  
CRIT provides a REPL for quick manual fuzzing of a variable in any saved curl request.  
  
<b>Highlights:</b>  
• Command history.  
• Payload prefixes and suffixes.  
• Output filtering with jq, ripgrep, and pup.  
• Built-in variable selector and editor.  
• Encoding and escaping handled automatically.  
• Tmux-based TUI. Pretty!  
  
<b>Installation:</b>  
1. `git clone https://github.com/delta-plus/crit; cd crit`  
2. `sudo apt-get install -y tmux ripgrep sd jq pup`  
3. `sd "base=''" "base='$(pwd)'"`  
  
  
## Usage  
  
<b>General:</b>
crit (options) [request]  
  
-j [filter] - jq filter  
-p [string] - prefix  
-r [regex]  - rg filter  
-s [string] - suffix  
-v [string] - target variable  
  
<b>REPL:</b>  
Toggle settings menu by pressing `tab`.  
Navigate command history with arrow keys.  
Scroll through output with `pgup` and `pgdn`.  
Clear output window with "clear".  
Exit CRIT with "exit".  
  
<b>Settings:</b>  
Navigate with `j` (down) and `k` (up).  
Press `enter` to select a target variable.  
Press `i` to edit the value of a variable.  
Press `v` to edit a variable with $EDITOR.  
  
  
## Examples  
Save a curl request using the browser's developer tools or an intercepting proxy such as mitmproxy or Burp Suite.  
The request below is sent when typing in the search bar on Wikipedia.  
![Pic 1](examples/1.png)
  
Run `crit -v q -j .pages[].title request` to select the "q" variable and filter titles on output.  
![Pic 2](examples/2.png)
  
Press `tab` to enter the settings menu, select the "limit" variable, and press `i`.  
Type "20" and press `enter` to double the number of titles returned.  
![Pic 3](examples/3.png)
![Pic 4](examples/4.png)
  
Save the following text as "request2":  
`curl -s -X POST https://countries.trevorblades.com/graphql -H 'Content-Type: application/json' -d '{"query":"{__type(name: \"Query\") { fields { name } } }"}'`  
  
Run the following command to create a GraphQL field introspection REPL.  
`crit -p '{__type(name: "' -s '") { fields { name } } }' -j '.data.__type.fields[].name' -v query request2`  
![Pic 1](examples/5.png)
  
This should give you some idea of how versatile a tool this little script can be.  
