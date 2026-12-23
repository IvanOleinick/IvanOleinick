# Pet Care & Boarding Platform

**Backend Developer · Team project · July–August 2026**

Our team built a platform for pet owners to book stays and for hotel staff to manage reservations and daily care. My main responsibility was the Node.js gateway between the React client and the team's Java services on AWS Lambda. I also contributed to the React booking flow and the Java cancellation logic.

## Following a booking across three layers

- **React and TypeScript.** I connected the existing calendar to the booking API. A draft stays editable if submission fails. After a successful request, the calendar shows the saved booking and its status.
- **Node.js and Express.** I implemented booking list and detail endpoints. I added role and ownership checks so clients could cancel their own pending or confirmed bookings.
- **Java and AWS Lambda.** I extended the team's cancellation logic to handle pending bookings and added JUnit tests for ownership and state transitions.

## Keeping care records private

Staff needed to assign and complete tasks. Owners needed a history of completed care for their own pets. I added six care-task endpoints and checked booking ownership before returning completed care records to a client. The response excludes internal staff information.

I also added five regression tests for booking responses. One checks that the gateway rejects a service response for the wrong booking instead of returning another customer's data.

## Integration and delivery

I documented 34 HTTP operations with OpenAPI 3.1 and Swagger UI. I also added a GitHub Actions workflow that runs gateway tests, publishes a Docker image to Amazon ECR and deploys it to Amazon ECS on Fargate.

The team repository is private. This case study describes my contributions without reproducing the team's source code.

[Back to my portfolio](https://github.com/IvanOleinick)
