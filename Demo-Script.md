# Prerequisites

* Install VS Code
* Install GitHub Copilot extension
* Install NodeJS (needs Node 22+) `winget install OpenJS.NodeJS.LTS`

## Set up your Copilot correctly:

Change to Agent mode:

![agent mode toggle](https://github.com/user-attachments/assets/4efd5dca-f693-4fff-b2c1-59ec44e724e2)

Pick the right model (testing on GPT 4.1 preview):

![pick GPT 4.1 preview](https://github.com/user-attachments/assets/b8d16eeb-858c-47a8-9443-d21a24a07986)


## Add the MCP server to your workspace config

Click Select Tools:

![click select tools](https://github.com/user-attachments/assets/b3499ec7-a8b4-44d4-bec5-0e4ea573ac47)

Select "Add MCP Server":

![select Add MCP server](https://github.com/user-attachments/assets/f8633149-bc09-455b-a70e-11fd092aa46a)

Select "Command (stdio)":

![select command](https://github.com/user-attachments/assets/dd6f6e81-7f82-4a9e-8028-5781401f0eb2)

Type in `npx -y mcp-server-typespec@latest` as the command to run:

![enter in command text](https://github.com/user-attachments/assets/edb50aca-656f-423b-a8d1-a438d4f098b9)

Give it a name, this doesn't matter, you can use `tsp mcp`:

![name mcp server](https://github.com/user-attachments/assets/412a106c-be6e-4506-9a91-7fabbee14659)

Select "User Settings" as the location to save it:

![image](https://github.com/user-attachments/assets/14770c7a-1036-4576-843a-8abda8385348)

It will open your user `settings.json` which should now have an entry that looks like this:

```json
"mcp": {
    "inputs": [],
    "servers": {
      "tsp mcp": {
        "type": "stdio",
        "command": "npx",
        "args": [
          "-y",
          "mcp-server-typespec@latest"
        ]
      }
    }
  },
```

At this point you can click "Start" to initialize the MCP server. It may take a minute to install and start.

![click start](https://github.com/user-attachments/assets/63324df7-9837-4dcd-9aa0-2cdbd26c8677)

You'll know it's ready when it says "4 tools" instead of "0 tools":

![loaded mcp](https://github.com/user-attachments/assets/e7ea13f9-31f3-4d35-b725-7a509beea14b)

# Starting the demo

Create a new empty folder and open VS Code there with Copilot open.