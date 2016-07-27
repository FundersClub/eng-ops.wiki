# Dev Environment Setup

1. Clone the repo

1. Run `install.sh`

1. Add these environment variables to your bashrc: (Get the keys and tokens from Heroku)
 ```bash
 export ENG_OPS_DJANGO_SECRET_KEY='<key>'
 export ENG_OPS_GITHUB_KEY="<key>"
 export ENG_OPS_ZENHUB_KEY='<key>'
 export GITHUB_ORGANIZATION='FundersClub'
 export SLACK_TOKEN='<key>'
 export ENG_OPS_ALLOWED_HOSTS='eng-ops.fundersclub.com,fundersclub-eng-ops.herokuapp.com'
 ```

1. `source ~/bashrc`

1. `workon eng-ops`

1. `./bin/restore-db`

1. `./run.sh`