### GET endpoints

List of all (available) offers: 
http://0.0.0.0:8080/offers

Information about a single offer by offer ID: 
http://0.0.0.0:8080/offers/35

List of expired offers: 
http://0.0.0.0:8080/offers?status=expired

List of pending offers: 
http://0.0.0.0:8080/offers?status=pending

List of cancelled offers: 
http://0.0.0.0:8080/offers?status=cancelled

List of available offers: 
http://0.0.0.0:8080/offers?status=available (this filter is applied by default)

List of offers filtered by user ID: 
http://0.0.0.0:8080/offers?user_id=198873

Combination of filters: 
http://0.0.0.0:8080/offers?user_id=198873&status=pending

### POST endpoint

You can create an offer by POSTing the following: to http://0.0.0.0:8080/offers

**Header:**

    Content-Type: application/json

**Body:**

    {
      "userId": 300922,
      "title": "Apple iPhone 8 - 64GB - Gold",
      "description": "The Apple iPhone offers a host of user-friendly features and a smooth interface.",
      "headline": "With box",
      "condition": "used",
      "availableFrom": "2017-11-21T14:00:00Z",
      "availableTo": "2017-12-07T11:45:00Z",
      "startingPrice": 100,
      "currency": "pounds",
      "category": "smart phones"
    }

### PUT endpoint

You can update the status of an offer (available/cancelled) by sending a PUT request to: http://0.0.0.0:8080/offers/36/status (36 is the offer ID)

**Header:**

    Content-Type: application/json

**Body to cancel an offer:**

    {
      "status": "cancelled"
    }

**Body to restore an offer:**

    {
      "status": "available"
    }
