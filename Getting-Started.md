## Getting Started

### Prerequisites
- Install [Node.js v12 or v14](https://nodejs.org/)
- Install Docker:
  - **Linux**: first install [the engine](https://docs.docker.com/engine/install/#server), then install [docker-compose](https://docs.docker.com/compose/install/)
  - **Windows**: install [Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/) and [Make for Windows](http://gnuwin32.sourceforge.net/packages/make.htm)
  - **Mac** - install [Docker Desktop on Mac](https://docs.docker.com/docker-for-mac/install/)
- Verify that the installations have succeeded. You should be able to run these commands and get similar output:
  ```
  $ node --version
  v14.5.0

  $ npm --version
  6.14.5

  $ make --version
  GNU Make 4.1
  ...

  $ docker --version
  Docker version 19.03.12, build 48a66213fe

  $ docker-compose --version
  docker-compose version 1.25.5, build 8a1c60f6
  ```
- Clone the repo, and install the Node.js dependencies of this project:
  ```bash
  $ git clone git@github.com:unicsmcr/unics_social_api.git
  # or you can clone with HTTPS

  $ cd unics_social_api

  $ npm install
  ```

-----

### Configuration
- You now need to create an `.env` file - this is a configuration file for the project. You can just copy the included `.env.example` to create yours. I would not recommend changing most values (exceptions being the SendGrid variables, detailed below) unless they cause problems.

> To get the email service working, you'll need to [create a SendGrid API key](https://sendgrid.com/) and go through [Single Sender Verification](https://sendgrid.com/docs/ui/sending-email/sender-verification/) for an email you have access to. You then need to set this email address and the SendGrid API key in the `.env` file (`SENDGRID_FROM_EMAIL` and `SENDGRID_TOKEN` respectively.)
> 
> This is due to security reasons on SendGrid's side which disallow you from using `noreply@unicsmcr.com` as you cannot prove you have access to that email, so the service is unable to send email as if it is from that address. This is why you have to use a personal email address that you have access to.

-----
### Running

- Launch the PostgreSQL database and its admin tool:
  ```bash
  $ docker-compose up -d
  # The -d flag means detached, so that the Docker process does not block your terminal.
  ```

- Launch UniCS Social Server!
  ```bash
  $ npm run build && node dist/app
  # Whenever you make changes, you will need to re-run this command.
  ```

- After you've made changes, you can run tests to ensure that nothing broke and the coverage is still high!
  ```
  $ npm test
  ```

- You can shutdown the database and its admin tool once you're done:
  ```
  $ docker-compose down
  ```