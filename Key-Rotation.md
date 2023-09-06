# BuildBuddy
1. Login to provisioner
2. Generate Teleport identity for buildbuddy for 90 days using:

    ```
    tctl auth sign -o identity --user buildbuddy --format file --ttl 2160h 
    ```

- vgijssel-dev / vgijssel-prod service account token 1Password

# GitHub
- PULUMI_ACCESS_TOKEN GitHub actions for Pulumi
- BUILDBUDDY_ORG_API_KEY for Provisioner environment for BuildBuddy stored as `GitHub Actions - Provisioner Environment`

