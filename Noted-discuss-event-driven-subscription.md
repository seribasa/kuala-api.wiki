* Positive flow for subscription
* Frontend Integration (needs get subscription endpoint by token) -> exists (already in development)
* Error handling flow discussed
> * Overview
> * Error Classification
> * Retry Strategy
> * Dead Letter Queue (DLQ)
> * State Management 

note:
* Change flow state diagram.
* 1 user only 1 correlation id

23 jan
* event duration for succeded event (complete flow)
* number of message for each queue services
* prevent data sensitive on log
* kuala api log correlation user_id & correlation_id