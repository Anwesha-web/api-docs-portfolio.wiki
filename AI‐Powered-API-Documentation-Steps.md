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


## Step 8: Update Your Script

Only change THIS part in your script:

    \"input\": \"Act as a senior technical writer.

    Generate professional API documentation using this structure:

    1. Endpoint & Method
    2. Description
    3. Authentication
    4. Request Parameters
    5. Request Example (curl + Python)
    6. Response Example
    7. Error Responses
    8. Notes / Edge Cases

    Ensure clear and production-ready Markdown.

    OpenAPI Spec:
    $SPEC\"

---

## Step 9: What You’ll See Now

Your docs.md will improve like:

### ✅ Before:
- Basic description  
- Simple response  

### ✅ After:
- Structured sections  
- Better examples  
- Real-world clarity  
- Interview-level quality  

---

## Step 9: Add Custom Context (Next Level)

You can guide AI further:

Example:

    This API belongs to a fintech payment system.
    Focus on security and validation.

👉 Output becomes domain-specific

---

## Step 10: Real Industry Trick

Companies don’t just say “generate docs”

They use:

    Strict templates + AI

Example mindset:

    Follow this exact format. Do not skip any section.


# 🚀 Goal: Multi API Automation

    Multiple APIs → AI → structured docs (auto-generated)

---

## 🧠 Two Real Approaches

### ✅ Approach 1 (Simple & Practical – START HERE)

- One openapi.yaml  
- Multiple endpoints inside it  
- Generate full documentation in one go  

---

### ✅ Approach 2 (Advanced – Later)

- Split each endpoint  
- Generate docs per API  
- Combine into structured docs site  

---

## 🧱 STEP 1: Expand Your OpenAPI File

Update your openapi.yaml:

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

      /users:
        get:
          summary: Get all users

      /users/{id}:
        get:
          summary: Get user by ID

---

## ⚠️ Small Fix (Important)

YAML doesn’t allow duplicate keys like `/users` twice.

Correct version:

    paths:
      /users:
        post:
          summary: Create user
        get:
          summary: Get all users

      /users/{id}:
        get:
          summary: Get user by ID

---

## 🧠 STEP 2: Update Your Prompt (Handle Multiple APIs)

Modify your prompt:

    Act as a senior technical writer.

    Generate complete API documentation for ALL endpoints.

    For EACH endpoint include:
    - Endpoint & Method
    - Description
    - Request Parameters
    - Request Example (curl + Python)
    - Response Example
    - Error Responses

    Structure the output clearly with headings per endpoint.

    OpenAPI Spec:
    $SPEC

---

## 🧱 STEP 3: Run Script (No change needed)

    ./generate-docs.sh

---

## 📄 Expected Output (docs.md)

Now instead of 1 API, you’ll see:

    POST /users
    → Create user

    GET /users
    → Get all users

    GET /users/{id}
    → Get user by ID

Each endpoint will include:
- description  
- examples  
- responses  

---

## 🔥 What You Just Achieved

    Multi-endpoint API → AI → Full documentation

👉 This is real SaaS documentation workflow

---

## 🧠 STEP 4: Make It Look Professional

Tell AI to:

- Add a Table of Contents at the top  
- Group endpoints logically  
- Use consistent formatting  

---

## 🧠 Add This to Prompt

    Also include:
    - Table of Contents
    - Section grouping (User APIs, etc.)

---

## 🚀 STEP 5: Real Industry Insight

- OpenAPI files often have 100+ endpoints  
- Documentation is generated automatically  
- Technical writers refine, not write from scratch


# 🚀 Split Docs per API (Production-Level)

## 🎯 Goal

    openapi.yaml → split → AI → multiple .md files

---

## 🧠 Key Idea

Instead of generating one big documentation file:

- Extract one endpoint at a time  
- Generate documentation per endpoint  
- Save each as a separate `.md` file  

---

## 🧱 STEP 1: Create Output Folder

    mkdir docs

---

## 🧱 STEP 2: Install yq

### Ubuntu:

    sudo apt install yq

### Mac:

    brew install yq

---

## 🧠 What is yq?

- YAML processor (like jq for JSON)  
- Helps extract specific API endpoints  

---

## 🧱 STEP 3: Create Script File

    touch split-docs.sh

Open it:

    nano split-docs.sh

---

## 🧱 STEP 4: Add Script

    #!/bin/bash

    mkdir -p docs

    # Loop through each endpoint
    for path in $(yq e '.paths | keys | .[]' openapi.yaml); do

      for method in $(yq e ".paths[\"$path\"] | keys | .[]" openapi.yaml); do

        # Extract specific endpoint
        SPEC=$(yq e ".paths[\"$path\"][\"$method\"]" openapi.yaml | sed 's/"/\\"/g')

        FILE_NAME=$(echo "$path-$method" | sed 's/\//_/g')

        curl https://api.openai.com/v1/responses \
          -H "Authorization: Bearer $OPENAI_API_KEY" \
          -H "Content-Type: application/json" \
          -d "{
            \"model\": \"gpt-4.1-mini\",
            \"input\": \"Generate API documentation for endpoint $method $path with examples:\n$SPEC\"
          }" \
        | jq -r '.output[0].content[0].text' > docs/$FILE_NAME.md

      done

    done

    echo "Split documentation generated in docs/ folder"

---

## 🧱 STEP 5: Make Script Executable

    chmod +x split-docs.sh

---

## 🧱 STEP 6: Run Script

    ./split-docs.sh

---

## 📂 Output Structure

    docs/
      _users-post.md
      _users-get.md
      _users_{id}-get.md

---

## 🔥 What You Built

    Monolithic API → Modular Documentation System

---

## 🧠 Optional Improvements

Better file names:

    users-create.md  
    users-list.md  
    users-get-by-id.md  

---

## 🚀 Why This Matters

- Automation mindset  
- YAML parsing (yq)  
- AI integration  
- Scalable documentation system  

---

## 🎯 Tasks

1. Install yq  
2. Create script  
3. Run script  
4. Check docs/ folder  

---

## 🚀 Next Step

Convert this into:

- GitHub project  
- Portfolio-ready README  
- Resume bullet points


# 🚀 STAGE 6: Python for AI Documentation (From Scratch)

## 🎯 Goal

Replace this:

    Bash → AI → docs.md

With:

    Python → AI → docs.md

---

## 🧱 STEP 1: Create New File

Inside your project folder:

    touch generate_docs.py

Open it:

    nano generate_docs.py

---

## 🧱 STEP 2: Your First Python Script (Minimal)

Paste this:

    import requests
    import json

    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json"
    }

    data = {
        "model": "gpt-4.1-mini",
        "input": "Write API documentation for POST /users with name and email"
    }

    response = requests.post(url, headers=headers, json=data)

    print(response.json())

---

## 🧠 Understand This (Very Important)

- requests → Used to call APIs  
- headers → Authentication (API key)  
- data → Your prompt  
- response → AI output  

---

## 🧱 STEP 3: Install requests

    pip install requests

---

## 🧱 STEP 4: Run Script

    python3 generate_docs.py

---

## 🎯 Expected Output

You’ll see:

- JSON response  
- Inside → "text": "API documentation..."  

---

## 🧠 STEP 5: Extract Only Useful Output

Update your script:

    import requests
    import json

    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json"
    }

    data = {
        "model": "gpt-4.1-mini",
        "input": "Write API documentation for POST /users with name and email"
    }

    response = requests.post(url, headers=headers, json=data)

    result = response.json()

    text_output = result["output"][0]["content"][0]["text"]

    print(text_output)

---

👉 Now you get clean documentation only

---

## 🧱 STEP 6: Save Output to File

Update script again:

    import requests
    import json

    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json"
    }

    data = {
        "model": "gpt-4.1-mini",
        "input": "Write API documentation for POST /users with name and email"
    }

    response = requests.post(url, headers=headers, json=data)

    result = response.json()

    text_output = result["output"][0]["content"][0]["text"]

    with open("docs.md", "w") as file:
        file.write(text_output)

    print("Documentation saved to docs.md")

---

## 🎯 What You Just Learned

- Call AI using Python  
- Parse JSON response  
- Extract useful data  
- Write to Markdown file

👉 Flow

    API call → JSON response → extract text → save file



# 🚀 STAGE 7: Read openapi.yaml in Python + Send to AI

👉 This is where you fully replace Bash and become job-ready.

---

## 🎯 Goal

    openapi.yaml → Python → AI → docs.md

---

## 🧱 STEP 1: Install Required Library

You need a YAML parser:

    pip install pyyaml

---

## 🧱 STEP 2: Update Your Python Script

Open your file:

    nano generate_docs.py

Replace everything with this:

    import requests
    import yaml

    # Step 1: Read OpenAPI file
    with open("openapi.yaml", "r") as file:
        spec = yaml.safe_load(file)

    # Convert YAML to string (for AI input)
    spec_text = str(spec)

    # Step 2: Setup API request
    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json"
    }

    prompt = f"""
    Act as a senior technical writer.

    Generate API documentation for all endpoints with:
    - Description
    - Request parameters
    - Examples (curl + Python)
    - Response
    - Error cases

    OpenAPI Spec:
    {spec_text}
    """

    data = {
        "model": "gpt-4.1-mini",
        "input": prompt
    }

    # Step 3: Call AI
    response = requests.post(url, headers=headers, json=data)

    result = response.json()

    # Step 4: Extract output
    text_output = result["output"][0]["content"][0]["text"]

    # Step 5: Save to file
    with open("docs.md", "w") as file:
        file.write(text_output)

    print("Documentation generated in docs.md")

---

## 🧠 Understand What Changed

### ✅ New: yaml.safe_load

    spec = yaml.safe_load(file)

👉 Converts YAML → Python dictionary

---

### ✅ New: spec_text = str(spec)

👉 Converts dictionary → text for AI

---

### ✅ Prompt is now dynamic

Instead of:

    "Write API docs..."

👉 You send actual API spec

---

## 🧱 STEP 3: Run Script

    python3 generate_docs.py

---

## 📄 Output

    docs.md

Now contains:

- All endpoints  
- Structured documentation  
- AI-generated content  

---

## 🔥 What You Just Achieved

    OpenAPI → Python → AI → Documentation

👉 This is exactly what your CV claims

---

## ⚠️ Small Improvement (Optional but Better)

Instead of:

    str(spec)

Use:

    import json
    spec_text = json.dumps(spec, indent=2)

👉 Cleaner input → better output

---

## 🎯 Your Task

- Install pyyaml  
- Update script  
- Run it  
- Check docs.md

# 🐍 Final Python Script: AI-Powered API Documentation Generator

    import requests
    import yaml
    import os

    # Step 1: Check if OpenAPI file exists
    if not os.path.exists("openapi.yaml"):
        print("Error: openapi.yaml not found")
        exit()

    # Step 2: Read OpenAPI file
    with open("openapi.yaml", "r") as file:
        spec = yaml.safe_load(file)

    # Convert YAML to string
    spec_text = str(spec)

    # Step 3: Get API Key from environment
    API_KEY = os.getenv("OPENAI_API_KEY")

    if not API_KEY:
        print("Error: OPENAI_API_KEY not set")
        exit()

    # Step 4: Setup API request
    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    }

    prompt = f"""
    Act as a senior technical writer.

    Generate API documentation for all endpoints with:
    - Description
    - Request parameters
    - Examples (curl + Python)
    - Response
    - Error cases

    OpenAPI Spec:
    {spec_text}
    """

    data = {
        "model": "gpt-4.1-mini",
        "input": prompt
    }

    # Step 5: Call AI API
    response = requests.post(url, headers=headers, json=data)

    if response.status_code != 200:
        print("Error calling API:")
        print(response.text)
        exit()

    # Step 6: Parse response safely
    try:
        result = response.json()
    except:
        print("Error parsing response")
        exit()

    # Step 7: Extract output safely
    try:
        text_output = result["output"][0]["content"][0]["text"]
    except:
        print("Unexpected response format")
        print(result)
        exit()

    # Step 8: Save to Markdown file
    with open("docs.md", "w") as file:
        file.write(text_output)

    print("Documentation successfully generated in docs.md")


# 🚀 STAGE 7: Multi-Step LLM Workflow (Advanced AI Usage)

## 🎯 Goal

    OpenAPI → AI (draft) → AI (refine) → AI (validate) → docs.md

---

## 🧠 Why Multi-Step?

Single-step AI:
- Generic output  
- Inconsistent formatting  

Multi-step AI:
- Cleaner  
- Structured  
- Professional  

---

## 🧱 Full Python Script

    import requests
    import yaml
    import os

    API_KEY = os.getenv("OPENAI_API_KEY")
    url = "https://api.openai.com/v1/responses"

    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    }

    def call_ai(prompt):
        data = {
            "model": "gpt-4.1-mini",
            "input": prompt
        }
        response = requests.post(url, headers=headers, json=data)
        return response.json()["output"][0]["content"][0]["text"]

    # Step 1: Read OpenAPI
    with open("openapi.yaml", "r") as file:
        spec = yaml.safe_load(file)

    spec_text = str(spec)

    # Step 2: Generate draft
    draft_prompt = f"""
    Generate API documentation from this OpenAPI spec:
    {spec_text}
    """
    draft = call_ai(draft_prompt)

    # Step 3: Refine output
    refine_prompt = f"""
    Improve the following API documentation:
    - Add proper headings
    - Format in Markdown
    - Add examples (curl + Python)

    Content:
    {draft}
    """
    refined = call_ai(refine_prompt)

    # Step 4: Validate output
    validate_prompt = f"""
    Check the following API documentation:
    - Ensure clarity
    - Ensure no missing sections
    - Fix any issues

    Content:
    {refined}
    """
    final_output = call_ai(validate_prompt)

    # Step 5: Save
    with open("docs.md", "w") as f:
        f.write(final_output)

    print("Multi-step documentation generated!")

---

## 🔥 What You Built

    Multi-step AI pipeline (LLM workflow)

---

# 🚀 STAGE 8: CI/CD + AI Integration (GitHub Actions)

## 🎯 Goal

    Git push → Run Python script → Generate docs → Auto-update repo

---

## 🧱 STEP 1: Initialize Git Repo

    git init
    git add .
    git commit -m "initial commit"

Push to GitHub.

---

## 🧱 STEP 2: Create Workflow Folder

    mkdir -p .github/workflows

---

## 🧱 STEP 3: Create Workflow File

    nano .github/workflows/docs.yml

---

## 🧱 STEP 4: Add GitHub Actions Config

    name: Generate API Docs

    on:
      push:
        branches:
          - main

    jobs:
      generate-docs:
        runs-on: ubuntu-latest

        steps:
          - name: Checkout repo
            uses: actions/checkout@v3

          - name: Setup Python
            uses: actions/setup-python@v4
            with:
              python-version: '3.10'

          - name: Install dependencies
            run: |
              pip install requests pyyaml

          - name: Run script
            run: |
              python generate_docs.py
            env:
              OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}

          - name: Commit and push docs
            run: |
              git config --global user.name "github-actions"
              git config --global user.email "actions@github.com"
              git add docs.md
              git commit -m "Auto-update docs" || echo "No changes"
              git push

---

## 🧱 STEP 5: Add API Key in GitHub

Go to:

    Repo → Settings → Secrets → Actions

Add:

    OPENAI_API_KEY = sk-xxxx

---

## 🧱 STEP 6: Push Code

    git add .
    git commit -m "add CI pipeline"
    git push

---

## 🎯 What Happens Now

    Git push
        ↓
    GitHub Actions runs
        ↓
    Python script runs
        ↓
    docs.md auto-updated

---

## 🔥 What You Built

    Docs-as-Code + AI + CI/CD pipeline

---

## 🧠 Final Outcome

You now have:

- AI-powered documentation generation  
- Python-based automation  
- Multi-step LLM workflow  
- CI/CD integration with GitHub Actions  

---

## 🎯 Interview Summary

> Built an AI-powered documentation pipeline using Python and OpenAPI, implemented multi-step LLM workflows for generating and refining API docs, and automated the process using GitHub Actions for continuous documentation updates.