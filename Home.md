Welcome to the PasswordGenerator wiki!
pr:
  branches:
    include:
      - master

pool:
  name: PierrePool

jobs:
- job: pr_summary_and_review
  displayName: "PR Summary and Code Review"

  variables:
    DEVOPS_PAT: $(DevOpsPAT)
    OPENAI_API_MODEL: "gpt-4o-mini"

  steps:

  # Step 1: Install Python and jq
  - script: |
      echo "=== Installing Python and jq ==="
      sudo apt-get update
      sudo apt-get install -y python3 python3-pip python3-venv jq
    displayName: "Install Python and jq"

  # Step 2: Set Up Python Environment
  - script: |
      echo "=== Setting up Python environment ==="
      python3 -m venv $(Agent.TempDirectory)/myenv
      source $(Agent.TempDirectory)/myenv/bin/activate
      pip install --upgrade pip
      pip install requests
      echo "=== Python environment setup complete ==="
    displayName: "Set Up Python Environment"

  # Step 3: Fetch and Save PR Details
  - script: |
      echo "=== Fetching Pull Request Details ==="

      PAT="$DEVOPS_PAT"
      if [ -z "$PAT" ]; then
          echo "Error: DEVOPS_PAT is not set."
          exit 1
      fi

      SOURCE_BRANCH="refs/heads/pigotest"
      TARGET_BRANCH="refs/heads/master"
      ORGANIZATION="pierre0854"
      PROJECT="PasswordGenerator"
      REPO="PasswordGenerator"

      PR_API_URL="https://dev.azure.com/$ORGANIZATION/$PROJECT/_apis/git/repositories/$REPO/pullRequests?searchCriteria.sourceRefName=$SOURCE_BRANCH&searchCriteria.targetRefName=$TARGET_BRANCH&api-version=7.0"
      echo "Constructed PR API URL: $PR_API_URL"

      PR_API_RESPONSE=$(curl -sS -u ":$PAT" "$PR_API_URL")
      if [ -z "$PR_API_RESPONSE" ]; then
          echo "Error: PR API response is empty."
          exit 1
      fi

      echo "Raw PR API Response:"
      echo "$PR_API_RESPONSE"

      PR_OUTPUT_FILE="$(Build.ArtifactStagingDirectory)/pr_details.json"
      mkdir -p $(Build.ArtifactStagingDirectory)
      echo "$PR_API_RESPONSE" | jq . > "$PR_OUTPUT_FILE"
      echo "PR details saved to $PR_OUTPUT_FILE"

      # Extract PR ID
      PR_ID=$(echo "$PR_API_RESPONSE" | jq -r '.value[0].pullRequestId')
      if [ -z "$PR_ID" ]; then
          echo "Error: PR ID could not be extracted."
          exit 1
      fi

      # Fetch Diff Details
      DIFF_API_URL="https://dev.azure.com/$ORGANIZATION/$PROJECT/_apis/git/repositories/$REPO/pullRequests/$PR_ID/commits?api-version=7.0"
      echo "Constructed Diff API URL: $DIFF_API_URL"

      DIFF_API_RESPONSE=$(curl -sS -u ":$PAT" "$DIFF_API_URL")
      if [ -z "$DIFF_API_RESPONSE" ]; then
          echo "Error: Diff API response is empty."
          exit 1
      fi

      DIFF_OUTPUT_FILE="$(Build.ArtifactStagingDirectory)/pr_diff.json"
      echo "$DIFF_API_RESPONSE" | jq . > "$DIFF_OUTPUT_FILE"
      echo "Diff details saved to $DIFF_OUTPUT_FILE"
    displayName: "Fetch and Save PR and Diff Details"

  # Step 4: Generate and Post PR Summary
  - script: |
      echo "=== Starting Python script for PR Summary ==="
      source $(Agent.TempDirectory)/myenv/bin/activate

      cat <<EOF > generate_pr_summary.py
      import os
      import requests
      import json

      # Paths to the PR and Diff details files
      pr_details_path = os.path.join(os.environ.get('BUILD_ARTIFACTSTAGINGDIRECTORY'), 'pr_details.json')
      diff_details_path = os.path.join(os.environ.get('BUILD_ARTIFACTSTAGINGDIRECTORY'), 'pr_diff.json')

      # Load PR details
      try:
          with open(pr_details_path, 'r', encoding='utf-8') as f:
              pr_details = json.load(f)
          with open(diff_details_path, 'r', encoding='utf-8') as f:
              diff_details = json.load(f)
      except FileNotFoundError as e:
          raise ValueError(f"Error: {e}")
      except json.JSONDecodeError as e:
          raise ValueError(f"Error decoding JSON: {e}")

      # Extract relevant information
      if not pr_details.get('value'):
          raise ValueError("No pull request details found in API response.")

      pr_id = pr_details['value'][0]['pullRequestId']
      diff_text = json.dumps(diff_details, indent=2)

      # Generate summary using OpenAI
      summary_prompt = (
          f"Analyze the pull request diff provided below and create a technical summary of the changes. "
          f"Your response should adhere to the following structure:\n\n"
          f"- **Modified Files and Components**: List the key files and components that were altered or added. "
          f"Provide specific examples, such as 'src/utils/helpers.js': Refactored for reusability.\n"
          f"- **Purpose of Changes**: Explain the purpose behind these changes. Examples include bug fixes, feature additions, or performance optimizations.\n"
          f"- **Specific Functionalities**: Describe the functionalities introduced, changed, or removed in detail. Examples might include enhanced logging, added input validation, or deprecated APIs.\n"
          f"- **Implications or Risks**: Outline potential effects or considerations stemming from the changes. Examples include compatibility issues, security concerns, or performance implications.\n\n"
          f"Provide a clear, concise, and professional summary that developers can use for context.\n\n"
          f"Here is the diff:\n\n{diff_text}"
      )
      openai_api_key = os.environ.get('OPENAI_API_KEY')
      ai_headers = {"Content-Type": "application/json", "Authorization": f"Bearer {openai_api_key}"}
      summary_payload = {
          "model": "gpt-4o-mini",
          "messages": [{"role": "user", "content": summary_prompt}],
          "temperature": 0.7
      }

      try:
          summary_response = requests.post("https://api.openai.com/v1/chat/completions", headers=ai_headers, json=summary_payload)
          summary_response.raise_for_status()
          summary_data = summary_response.json()

          # Extract the summary
          summary_text = summary_data['choices'][0]['message']['content'].strip()

          # Post the summary as a comment on the PR
          devops_pat = os.environ.get("DEVOPS_PAT")
          organization = "pierre0854"
          project_name = "PasswordGenerator"
          repo_name = "PasswordGenerator"

          comment_url = f"https://dev.azure.com/{organization}/{project_name}/_apis/git/repositories/{repo_name}/pullRequests/{pr_id}/threads?api-version=7.0"
          comment_payload = {
              "comments": [{"content": f"**AI Summary:**\\n{summary_text}", "commentType": "text"}],
              "status": "active"
          }
          headers = {'Authorization': f'Bearer {devops_pat}', 'Content-Type': 'application/json'}
          comment_response = requests.post(comment_url, headers=headers, json=comment_payload)
          comment_response.raise_for_status()

          print("PR Summary successfully posted as a comment.")

      except requests.exceptions.RequestException as e:
          print(f"Error during API request: {e}")

      EOF

      python generate_pr_summary.py
    displayName: "Generate and Post PR Summary"
    env:
      DEVOPS_PAT: $(DevOpsPAT)
      OPENAI_API_KEY: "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"

  # Step 5: Completion Message
  - script: |
      echo "PR Summary and Code Review job completed successfully."
    displayName: "Job Completion Message"
