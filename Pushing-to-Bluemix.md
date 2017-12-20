1.  Create a user-provided service with your Watson Work Services app credentials:
    ```
    cf uups ww-open-space-creds -p '{
        "APP_ID": "<app ID>",
        "APP_SECRET": "<app secret>"
    }'
    ```
1.  Change the host in `manfiest.yml` (on line 8) to a new, unique hostname (this will be the subdomain on `mybluemix.net` for your app).
1.  Build and push the app using `yarn push`.