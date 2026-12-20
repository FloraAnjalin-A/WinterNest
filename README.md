# WinterNest — Family Winter Safety

Serverless family safety and check-in web app built for the AWS hackathon. Families join a shared room code (`NEST-ETSH` or `DEMO`) to share daily wellness check-ins, view live winter weather, and trigger email alerts.

## Architecture
- **Frontend:** Static `index.html` hosted on Amazon S3 (`winternest-app-2026`, `ap-southeast-2`)
- **Backend API:** AWS Lambda Function URL (`GET` / `POST` for check-ins and alerts)
- **Database:** Amazon DynamoDB
- **Weather:** Open-Meteo API with winter fallback advisories

## Notes
- **Live demo:** http://winternest-app-2026.s3-website-ap-southeast-2.amazonaws.com (room code: `NEST-ETSH`)
- **Voice notes:** Browser `MediaRecorder` requires a secure context (HTTPS via CloudFront or `localhost`); on plain HTTP S3 website endpoints, text check-ins work normally.
- **Privacy:** Do not commit personal emails, passwords, or secret keys to the repository.
