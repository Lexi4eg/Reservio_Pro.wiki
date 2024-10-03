# Reservio_Pro Technical Documentation
Welcome to the Reservio_Pro wiki, where you'll find all the technical documentation related to the project.

## Overview
Reservio_Pro includes an iOS application developed with SwiftUI, designed to allow users to reserve a table at a venue. Users can input various details for their reservation, and the system handles the reservation process through integrations with a backend microservice architecture and a PostgreSQL database.

Input Fields
The following information can be entered by users through the app:

* First Name
* Last Name
* Date
* Number of People (peopleCount)
* Email
* Phone Number
* Special Requests
* High Chair Requirement
* Table ID
* Number of Chairs

While certain fields, like the reservation date, are mandatory for each order, other details such as first name and last name are saved in the user's profile along with their profile picture and loyalty points for future use.

## Table Availability Check
Once the user selects a reservation time and date, the application checks table availability by calling the checkTablesByTime API. This API interacts with a microservice that queries the PostgreSQL database to verify if a table is available at the specified time. If the table is already booked, the corresponding option is disabled, preventing the user from selecting it.

## Reservation Preview and Confirmation
After selecting a valid date and table, the user is directed to the preview and save view, where they can review their reservation details. Upon confirmation, the reservation is made with an animated transition to enhance the user experience.

## Reservation Creation Workflow
When the user confirms the reservation, the frontend sends a request to the sendReservation REST API, which triggers a Kafka event. This event is consumed by a backend service that creates a new entry in the database. In parallel, a confirmation event is generated in a separate Kafka topic.

## Confirmation View
In the confirmation view, the frontend calls the getConfirmations API, which retrieves all reservation confirmations for the user by consuming the confirmation events and saving the data in the database. Kafka is used in this system to handle high data loads and ensure throughput, and it can be scaled horizontally in the future using Kubernetes (K8s) when necessary.

## Data Analytics Pipeline
The reservation events from the Kafka topic are consumed by a data pipeline for analytics purposes. The pipeline cleans the data and processes it in batches of 20 entries. Once processed, it generates a Matplotlib plot with the reservation date and the number of people per reservation. These plots are used to derive KPIs and other performance metrics.

## Custom Logging System
The custom logging system leverages multiple Kafka producers distributed throughout the application and a centralized Kafka consumer. This architecture allows the administrator to conveniently monitor and track all application activity in a unified console. By consolidating logs from different components into a single stream, it provides real-time insights and improves visibility across the entire system.

## Architectural Overview of Reservio_Pro
![Screenshot 2024-10-03 at 20 57 11](https://github.com/user-attachments/assets/3e1949f9-76b0-4ec5-a72e-535c9926cbf9)


