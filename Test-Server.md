This is tutorial how to setup multiple host in firebase: https://angularfirebase.com/lessons/deploy-multiple-sites-to-firebase-hosting/

PCD have 2 host

personal-card-1407a is production main host

pcd-test is test host

# How to deploy test host in PCD
firebase deploy --only hosting:pcd-test

# Normal Angular Firebase Host
Everytimes

ng build --prod

firebase deploy

https://alligator.io/angular/deploying-angular-app-to-firebase/

Popup Login name change

https://stackoverflow.com/questions/47532134/changing-the-domain-shown-by-google-account-chooser

api Credentials api OAuth add whitelist https://console.developers.google.com/apis/credentials?project=personal-card-1407a&authuser=1