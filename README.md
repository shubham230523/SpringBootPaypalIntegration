# SpringBootPaypalIntegration

A simple PayPal payment gateway integration built using Spring Boot and Java.  
This project demonstrates how to integrate PayPal payments into a Spring Boot application using the PayPal REST API and Sandbox environment.

---

## Features

- PayPal payment integration
- Create and execute payments
- Sandbox payment testing
- Success and cancel payment handling
- REST-based backend architecture
- Clean Spring Boot project structure
- Easy to extend for e-commerce applications

---

## Tech Stack

- Java
- Spring Boot
- Maven
- PayPal REST SDK
- REST API

---

## Project Structure

```text
src
 ┣ main
 ┃ ┣ java
 ┃ ┃ ┗ com
 ┃ ┃    ┣ controller
 ┃ ┃    ┣ service
 ┃ ┃    ┣ config
 ┃ ┃    ┗ model
 ┃ ┗ resources
 ┃    ┗ application.properties
 ┣ test
pom.xml
```

---

## Maven Dependencies

```xml
<dependencies>

    <dependency>
        <groupId>com.paypal.sdk</groupId>
        <artifactId>paypal-core</artifactId>
        <version>1.7.2</version>
    </dependency>

    <dependency>
        <groupId>com.paypal.sdk</groupId>
        <artifactId>rest-api-sdk</artifactId>
        <version>1.14.0</version>
    </dependency>

</dependencies>
```

---

## PayPal Sandbox Setup

1. Create a PayPal Developer account  
   https://developer.paypal.com/

2. Create a Sandbox Business Account

3. Generate:
   - Client ID
   - Secret Key

4. Add credentials to `application.properties`

---

## Configuration

Update `application.properties`:

```properties
paypal.mode=sandbox
paypal.client.id=YOUR_CLIENT_ID
paypal.client.secret=YOUR_CLIENT_SECRET
```

---

## Running the Project

### Clone Repository

```bash
git clone https://github.com/shubham230523/SpringBootPaypalIntegration.git
cd SpringBootPaypalIntegration
```

### Run Using Maven

```bash
./mvnw spring-boot:run
```

or

```bash
mvn spring-boot:run
```

Application will start on:

```text
http://localhost:8080
```

---

## Payment Flow

1. User initiates payment
2. Spring Boot application creates PayPal payment
3. User is redirected to PayPal Sandbox
4. User approves or cancels payment
5. PayPal redirects back to success/cancel endpoint
6. Payment gets executed

---

## API Endpoints

### Create Payment

```http
POST /payment/create
```

### Payment Success

```http
GET /payment/success
```

### Payment Cancel

```http
GET /payment/cancel
```

---

## Example Use Cases

- E-commerce applications
- Subscription systems
- Donation platforms
- Online booking systems
- SaaS billing systems

---

## Future Improvements

- PayPal Webhook integration
- Subscription payments
- JWT Authentication
- Order management
- Docker support
- Production deployment configuration
- Payment history tracking

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Add new feature"
```

4. Push changes

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## License

This project is licensed under the MIT License.

---

## Repository

https://github.com/shubham230523/SpringBootPaypalIntegration
