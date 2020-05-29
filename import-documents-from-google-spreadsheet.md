Create a service account key in google console (it is a JSON file) following the documentation on the lib we use to get things out of google spreadsheet https://gspread.readthedocs.io/en/latest/index.html

Remember to enable Google Sheets API ;)

Add the file into the folder ./docker/private as we have to mount into docker to be used.

Now, add following environmental variables to your .env file:

    GOOGLE_SPREADHSEEET_ID=xyzXYZ
    GOOGLE_SPREADHSEEET_SERVICE_ACCOUNT_KEY=/private/google-service-account.json

the Gooogle_Spreatsheet_id is optional as you can specify gsid in the command directly.

run the test importer (use --fake) to analyse connectivity

    docker exec -it docker_miller_1 python manage.py document_import_from_google_spreadsheet --fake