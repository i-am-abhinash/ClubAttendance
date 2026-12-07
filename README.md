# MITRA Attendance

<p align="center">
  <img src="./docs/readme-hero.svg" width="100%" alt="MITRA Attendance — Member, team &amp; attendance analytics" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;·&nbsp; <a href="#key-features">Key Features</a> &nbsp;·&nbsp; <a href="#system-architecture">System Architecture</a> &nbsp;·&nbsp; <a href="#technology-stack">Technology Stack</a> &nbsp;·&nbsp; <a href="#project-structure">Project Structure</a> &nbsp;·&nbsp; <a href="#analytics-architecture">Analytics Architecture</a>
</p>

<div align="center">

  <img src="./public/mitra-logo.png" alt="MITRA Logo" width="120"/>

  

  <p><strong>Centralized Attendance, Member, Team and Analytics Management</strong></p>

  <p>
    <a href="https://mitra-attendance.web.app">Live Application</a> •
    <a href="https://github.com/i-am-abhinash/ClubAttendance">GitHub Repository</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
    <img src="https://img.shields.io/badge/Vite-Frontend-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
    <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase"/>
    <img src="https://img.shields.io/badge/Firestore-Database-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firestore"/>
    <img src="https://img.shields.io/badge/TailwindCSS-Styling-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  </p>

</div>

## Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Attendance Management](#attendance-management)
- [Attendance Analytics](#attendance-analytics)
- [Excel Integration](#excel-integration)
- [Database](#database)
- [Security and Access Control](#security-and-access-control)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Application Workflow](#application-workflow)
- [User Interface](#user-interface)
- [Responsive Design](#responsive-design)
- [Deployment](#deployment)
- [Future Improvements](#future-improvements)
- [Project Information](#project-information)
- [Environment Configuration](#environment-configuration)
- [Data Flow](#data-flow)
- [Analytics Architecture](#analytics-architecture)
- [About MITRA](#about-mitra)

## Overview

The MITRA Club Attendance Portal is a centralized web application developed for managing attendance and member information within MITRA — Machine Intelligence Technology Research and Advancement.

The portal provides a single platform for managing:

Club members

Teams

Team leaders

Attendance

External members

Attendance analytics

Individual member information

Team-level statistics

Club-wide statistics

Attendance reports

The application uses Firebase Authentication for authentication and Cloud Firestore for application data.

The frontend is built using React and Vite, with a responsive interface designed for desktop, laptop, tablet and mobile use.

## Problem Statement

Managing attendance for a student organization with multiple teams can become difficult when attendance and member information are maintained manually.

Traditional attendance management can result in:

Scattered attendance records

Difficulty managing multiple teams

Manual attendance calculations

Difficulty tracking individual members

Limited visibility into team attendance

Difficulty generating attendance reports

Different access requirements for administrators and team leaders

Difficulty incorporating spreadsheet-based attendance records into the system

A centralized system is therefore required to manage club members, teams and attendance information efficiently.

## Proposed Solution

The MITRA Club Attendance Portal provides a centralized digital solution for managing the club's attendance ecosystem.

Module

Purpose

Member Management

Manage club members and their information

Team Management

Organize members into teams

Attendance

Maintain member attendance records

Analytics

Analyze club, team and individual attendance

Excel Import

Import attendance information from spreadsheets

Reports

Export attendance information

Authentication

Secure user authentication

Access Control

Control access according to user roles

The system gives administrators a complete view of the club while giving team leaders and members access appropriate to their responsibilities.

## Objectives

The main objectives of the project are:

Centralize MITRA club member information.

Provide a structured team management system.

Maintain attendance records digitally.

Provide consistent attendance calculations.

Provide club-wide attendance analytics.

Provide team-wise attendance analytics.

Provide individual attendance information.

Support members who are not assigned to a team.

Allow attendance information to be imported from Excel.

Provide downloadable attendance reports.

Implement role-based access control.

Provide a responsive interface for desktop and mobile devices.

## Key Features

Member Management

The member management system provides administrators with tools for managing club members.

Features include:

View club members

Search members

View individual member information

Assign members to teams

Manage member roles

View individual attendance information

Team Management

The portal organizes club members into teams.

Administrators can:

Create and manage teams

View team members

Assign members to teams

Assign team leaders

View team attendance

View team analytics

## Attendance Management

The portal provides centralized attendance management.

Attendance information is associated with individual members and dates.

The system supports:

Present attendance

Late attendance

Absent attendance

Attendance history

Attendance statistics

Team attendance

Club-wide attendance

Individual attendance

## User Roles

The application implements role-based access control.

The primary application roles are:

Admin
Team Leader
Member

External members are club members without an assigned operational team.

Admin

The Admin has club-wide access.

An administrator can:

View the complete club

Manage members

Manage teams

Assign members to teams

Manage team leaders

View club-wide attendance

Manage attendance

View team analytics

View individual member information

Import attendance data

Export attendance reports

Access administrative settings

The Admin role represents the highest application-level access within the attendance portal.

Team Leader

A Team Leader is associated with a particular team.

Team leaders can access information related to their assigned team, including:

View their team

View team members

View team attendance

View team analytics

View relevant member information

Team leaders do not receive unrestricted club-wide administrative access.

Member

A normal club Member can access their own information.

Members can:

Log into the portal

View their attendance

View attendance history

View their attendance statistics

Members do not have administrative privileges.

External Members

An External Member is a club member who is not assigned to one of the operational teams.

External members remain part of the club and their attendance is included in club-level attendance calculations.

They contribute to:

Total club membership

Overall club attendance

Individual attendance statistics

Attendance reports

## Attendance Management

Attendance records are associated with:

Member

Team

Date

Attendance status

Person who marked the attendance

Timestamp

The system maintains date-wise attendance records and supports attendance analytics at member, team and club levels.

## Attendance Analytics

The portal provides attendance analytics at three major levels.

Club-Level Analytics

Administrators can view overall club attendance information, including:

Total members

Team information

Overall attendance percentage

Attendance distribution

Attendance trends

Team-level comparisons

Team-Level Analytics

Team pages provide attendance information for members belonging to the selected team.

Team analytics can include:

Total team members

Team attendance percentage

Present count

Late count

Absent count

Attendance trends

Individual Analytics

Individual member information can include:

Attendance history

Present count

Late count

Absent count

Attendance percentage

Attendance trends

Attendance Calculation

The application uses a centralized attendance calculation system.

Status

Attendance Weight

Present

1.0

Late

0.5

Absent

0.0

The attendance percentage is calculated using:

Attendance Percentage =
(Present + (Late × 0.5))
------------------------ × 100
(Present + Late + Absent)

Attendance records without a valid attendance status are not included in the calculation.

## Excel Integration

The portal supports Excel-based attendance data processing.

The application uses SheetJS (xlsx) to process spreadsheet data.

The Excel workflow allows attendance information maintained in spreadsheets to be incorporated into the application.

Import Process

Excel File
    |
    v
File Upload
    |
    v
Excel Parsing
    |
    v
Registration Number Matching
    |
    v
Date & Attendance Detection
    |
    v
Attendance Validation
    |
    v
Firestore

The system can match spreadsheet records with existing club members using their registration number.

Attendance records can then be created or updated in Firestore.

Attendance Export

The application supports attendance reporting and Excel export.

Exported attendance information can contain:

Member name

Registration number

Email

Branch

Team

Role

Date-wise attendance

Present count

Late count

Absent count

Attendance percentage

Reports can be used for further analysis and club administration.

## Database

The project uses Cloud Firestore as its primary application database.

The major operational collections are:

users
teams
attendance

users

The users collection stores club member and application-user information.

Typical fields include:

name
email
regdNo
role
teamId

The teamId associates a member with a particular team.

If a member has no team assignment, the member can be treated as an external member.

teams

The teams collection stores information about the club's teams.

Teams provide the organizational structure used by the portal.

attendance

The attendance collection stores member attendance records.

Attendance records contain information such as:

userId
teamId
date
status
markedBy
markedAt

The application uses member/date-based attendance identification to prevent duplicate attendance records for the same member on the same date.

## Security and Access Control

Security is implemented using multiple layers.

Authentication

The application uses Firebase Authentication to authenticate users.

Authorization

Application authorization is based on user roles.

                    Authentication
                          |
                          v
                     User Role
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
        Admin        Team Leader        Member
          |               |               |
          v               v               v
      Whole Club       Own Team       Own Data

Firestore Security

Firestore Security Rules provide database-level authorization.

This means access restrictions are not dependent only on the frontend interface.

## System Architecture

The portal follows a React + Firebase architecture.

                         USER
                           |
                           v
                +--------------------+
                |   React Frontend   |
                |                    |
                | React 19           |
                | Vite               |
                | React Router       |
                | Tailwind CSS       |
                +---------+----------+
                          |
             +------------+------------+
             |                         |
             v                         v
   +-----------------+       +--------------------+
   | Firebase Auth   |       | Cloud Firestore    |
   |                 |       |                    |
   | Authentication  |       | users              |
   |                 |       | teams              |
   +-----------------+       | attendance         |
                             +----------+---------+
                                        |
                                        v
                             +--------------------+
                             | Firestore Rules    |
                             |                    |
                             | Role-based access  |
                             +--------------------+

## Technology Stack

Layer

Technology

Frontend

React 19

Language

JavaScript / JSX

Build Tool

Vite

Routing

React Router

Styling

Tailwind CSS

Icons

Lucide React

Charts

Recharts

Authentication

Firebase Authentication

## Database

Cloud Firestore

Hosting

Firebase Hosting

Excel Processing

SheetJS / XLSX

Runtime / Package Manager

Node.js / npm

## Project Structure

ClubAttendance/
|
+-- public/
|
+-- src/
|   +-- assets/
|   +-- components/
|   +-- context/
|   +-- pages/
|   |   +-- admin/
|   |   +-- auth/
|   |   +-- leader/
|   |   +-- member/
|   |   +-- settings/
|   |   +-- shared/
|   |
|   +-- routes/
|   +-- services/
|   +-- utils/
|   |
|   +-- App.jsx
|   +-- main.jsx
|   +-- index.css
|
+-- firebase/
|   +-- firestore.rules
|
+-- scripts/
|
+-- index.html
+-- package.json
+-- firebase.json
+-- vite.config.js
+-- tailwind.config.js
+-- README.md

## Application Workflow

The overall application workflow is:

                    +---------------+
                    |     User      |
                    +-------+-------+
                            |
                            v
                    +---------------+
                    |     Login     |
                    +-------+-------+
                            |
                            v
                 +---------------------+
                 | Firebase Auth       |
                 +----------+----------+
                            |
                            v
                    +---------------+
                    | Identify Role |
                    +-------+-------+
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
          ADMIN        TEAM LEADER      MEMBER
             |              |              |
             v              v              v
        Club Data       Team Data      Own Data
             |              |              |
             +--------------+--------------+
                            |
                            v
                   Attendance & Analytics
                            |
                            v
                     Reports / Export

## User Interface

The portal uses a modern dashboard-oriented interface.

The UI includes:

MITRA branding

Responsive navigation

Dashboard cards

Attendance charts

Team dashboards

Member dashboards

Search functionality

Attendance filters

Analytics views

Theme support

Responsive layouts

The application also uses a dedicated MITRA favicon and application title through the main HTML entry point.

## Responsive Design

The portal is designed to support:

Desktop • Laptop • Tablet • Mobile

The UI uses responsive layouts so that important functionality remains accessible on smaller screens.

## Deployment

The application is deployed using Firebase Hosting.

<div align="center">

Live Application

<a href="https://mitra-attendance.web.app">
  <img src="https://img.shields.io/badge/OPEN%20MITRA%20ATTENDANCE-000000?style=for-the-badge" alt="Open MITRA Attendance"/>
</a>

<br/><br/>

<a href="https://mitra-attendance.web.app">
  https://mitra-attendance.web.app
</a>

</div>

Source Repository

<div align="center">

<a href="https://github.com/i-am-abhinash/ClubAttendance">
  https://github.com/i-am-abhinash/ClubAttendance
</a>

</div>

The production application uses Firebase Hosting for the frontend and Firebase services for authentication and database operations.

## Environment Configuration

Firebase configuration is supplied through environment variables.

The project uses Firebase configuration values such as:

VITE_FIREBASE_API_KEY
VITE_FIREBASE_AUTH_DOMAIN
VITE_FIREBASE_PROJECT_ID
VITE_FIREBASE_STORAGE_BUCKET
VITE_FIREBASE_MESSAGING_SENDER_ID
VITE_FIREBASE_APP_ID
VITE_FIREBASE_MEASUREMENT_ID

Sensitive environment files should not be committed to the repository.

## Data Flow

The main attendance data flow is:

                  Attendance Input
                         |
              +----------+----------+
              |                     |
              v                     v
        Application UI          Excel File
              |                     |
              |                     v
              |               Excel Parser
              |                     |
              +----------+----------+
                         |
                         v
                 Member Matching
                         |
                         v
                   Validation
                         |
                         v
                  Cloud Firestore
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           Member       Team        Club
         Analytics   Analytics    Analytics
             |           |           |
             +-----------+-----------+
                         |
                         v
                    Reports

## Analytics Architecture

Attendance information is processed before being presented through the dashboard.

Firestore Attendance
        |
        v
Attendance Service
        |
        v
Analytics Utilities
        |
        +--------------+
        |              |
        v              v
Member Statistics   Team Statistics
        |              |
        +-------+------+
                |
                v
        Club Statistics
                |
                v
        Dashboard Charts

This separation allows attendance data processing and UI presentation to remain independent.

## Future Improvements

Possible future improvements include:

Advanced attendance notifications

Automated attendance reminders

Detailed attendance audit logs

More advanced reporting filters

Additional administrative analytics

Expanded MITRA club-management modules

Enhanced reporting and data validation

## About MITRA

MITRA — Machine Intelligence Technology Research and Advancement is a student-oriented technical club focused on technology, innovation, research and project development.

The MITRA Club Attendance Portal is designed to support the club's internal member and attendance management requirements.

## Project Information

Item

Details

Project

MITRA Club Attendance Portal

Organization

MITRA Club

Institution

Vishnu Institute of Technology

Frontend

React 19 + Vite

## Database

Cloud Firestore

Authentication

Firebase Authentication

Hosting

Firebase Hosting

Repository

GitHub Repository

Live Application

MITRA Attendance Portal

<div align="center">

MITRA Club Attendance Portal

Centralized Attendance • Team Management • Analytics

MITRA — Vishnu Institute of Technology

</div>
