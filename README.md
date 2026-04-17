# 🗳️ Online Voting System

A robust command-line Online Voting System built with **Java**, **JDBC**, and **MySQL**. This application enables secure voting with role-based access for voters and administrators.

## 📋 Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Build and Run](#build-and-run)
- [Usage](#usage)
- [Future Improvements](#future-improvements)

## ✨ Features

### 👥 User (Voter) Features

- **Account Management**
  - Sign-up with comprehensive information (Name, Age ≥ 18, Email, Phone, Password, Address)
  - Secure login with email and password
  - Update personal information (age, phone number, address)

- **Voting Operations**
  - Vote in active elections specific to their address
  - One vote per election (enforced at database level)
  - View detailed voting history with election and candidate names
  - View previous election results

- **Session Management**
  - Secure logout functionality

### 🛡️ Admin Features

- **Election Management**
  - Create new elections (year, name, description, dates, status)
  - Define election scope by address (state/district/city/area)
  - Start elections (status: RUNNING)
  - Terminate elections (status: ENDED)
  - View all elections

- **Candidate Management**
  - Add candidates with party affiliation
  - Update candidate information
  - Delete candidates
  - List all candidates

- **Voter Management**
  - View all registered voters
  - Update voter information
  - Remove voters from the system

- **Results Management**
  - Announce election results
  - View detailed results with vote counts
  - Track election history

## 🛠️ Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Java (Console Application) |
| Database | MySQL |
| Database Access | JDBC (Java Database Connectivity) |
| JDBC Driver | MySQL Connector/J (v9.5.0+) |
| Build/Run | javac and java (Command Line) |

## 📁 Project Structure
