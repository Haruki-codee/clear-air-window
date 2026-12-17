# Clear Air Window

Helps a campus cricket captain pick a time and ground for practice
during winter smog, by comparing nearby air-quality readings and
showing when each station last reported.

## The hard part
Some grounds have a station next door. Others only have a far
station with an old reading. The app shows distance, last-reported
time, and a confidence label so the comparison is fair.

## Confidence rules
- Close = station within 3 km
- Fresh = reported within the last 2 hours
- High = close and fresh
- Medium = only one of the two
- Low = neither

## AWS services (planned)
- EventBridge: runs on a timer
- Lambda: fetches readings from OpenAQ
- DynamoDB: stores the latest readings
- Amplify: hosts the web page
