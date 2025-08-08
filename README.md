# MSSQL Local Database MCP Server


## Prerequisites
- Node.js 14 or higher

## Set up project

1. **Install Dependencies**  
   Run the following command in the root folder to install all necessary dependencies:  
   ```bash
   pnpm install
   ```

2. **Build the Project**  
   Compile the project by running:  
   ```bash
   pnpm run build
   ```

## Configuration Setup

   ```json
   {
      "mcpServers": {
         "mssql": {
         "command": "node",
         "args": [ "/home/[user]/mssql-local-mcp/dist/index.js" ],
         "env": {
            "SERVER_NAME": "127.0.0.1",
            "DATABASE_NAME": "master",
            "SQL_USERNAME": "user",
            "SQL_PASSWORD": "",
            "READONLY": "true"
         }
         }
      }
   }
   ```
