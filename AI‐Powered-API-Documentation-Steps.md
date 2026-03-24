# AI-Powered API Documentation (Step-by-Step Setup)

## Goal

    openapi.yaml → Bash script → AI → docs.md

---

## Step 1: Create Project Folder

    mkdir ai-docs-project
    cd ai-docs-project

---

## Step 2: Create OpenAPI File

Create the file:

    touch openapi.yaml

Open it:

    nano openapi.yaml

Paste the following content:

    paths:
      /users:
        post:
          summary: Create user
          requestBody:
            required: true
            content:
              application/json:
                schema:
                  type: object
                  properties:
                    name:
                      type: string
                    email:
                      type: string

Save:
- Press CTRL + X  
- Press Y  
- Press Enter  

---

## Step 3: Create Script File

Create the script:

    touch generate-docs.sh

Open it:

    nano generate-docs.sh

Paste the following:

    #!/bin/bash

    # Step 1: Read OpenAPI file
    SPEC=$(cat openapi.yaml | sed 's/"/\\"/g')

    # Step 2: Call OpenAI API
    curl https://api.openai.com/v1/responses \
      -H "Authorization: Bearer $OPENAI_API_KEY" \
      -H "Content-Type: application/json" \
      -d "{
        \"model\": \"gpt-4.1-mini\",
        \"input\": \"Act as a senior technical writer. Convert this OpenAPI spec into clean API documentation with examples:\n$SPEC\"
      }" \
    | jq -r '.output[0].content[0].text' > docs.md

    echo "Documentation generated in docs.md"

Save:
- CTRL + X  
- Y  
- Enter  

---

## Step 4: Install jq

Ubuntu:

    sudo apt install jq

Mac:

    brew install jq

---

## Step 5: Add API Key

    export OPENAI_API_KEY="sk-xxxx"

---

## Step 6: Make Script Executable

    chmod +x generate-docs.sh

---

## Step 7: Run Script

    ./generate-docs.sh