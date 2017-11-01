# Supported endpoints

List of all (available) offers: http://0.0.0.0:8080/offers

Information about a single offer by offer ID: http://0.0.0.0:8080/offers/35

List of expired offers: http://0.0.0.0:8080/offers?status=expired

List of pending offers: http://0.0.0.0:8080/offers?status=pending

List of cancelled offers: http://0.0.0.0:8080/offers?status=cancelled

List of available offers: http://0.0.0.0:8080/offers?status=available (this filter is applied by default)

List of offers filtered by user ID: http://0.0.0.0:8080/offers?user_id=198873

Combination of filters: http://0.0.0.0:8080/offers?user_id=198873&status=pending
