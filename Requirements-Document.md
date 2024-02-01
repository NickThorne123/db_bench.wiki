System Requirements - Version 1.0

# Abstract / Executive Summary

## Background

Rockstone Data is a software application development company founded in 2018 by Nick Thorne. [1]

The company has recently utilised a new column-orientated database called ClickHouseDB to host very large time series data tables. This class of database outperforms traditional row-orientated databases in both speed and storage.

The project aim is to create an interactive demonstrator running on Rockstone Data’s website clearly demonstrating these benefits vs ‘traditional’ or row-orientated databases.

# 1 Introduction

## 1.1 Purpose of the document

This document is a detailed list of requirements agreed upon by the stakeholders of the project and the apprentices of Southampton Solent University. It will thoroughly explain an overview of the project, the priority of its requirements, the scope of the project and the plan of work to complete each sprint.

## 1.2 Scope of the software

The system will be a Dashboard web application hosted on Docker containers, featuring a line plot depicting comparison data from ClickHouseDB. Our group will design, develop, test and deploy the software according to the requested requirements supplied by the project sponsor, Rockstone Data.

The work will be divided into three sprints, between 22nd January and 17th May 2024, with the first sprint over three weeks, the second over four, and the third over eight.  The requirements and project plan will be drafted in the first sprint, including role and task allocation.

In the second sprint, the team shall provide a working Proof of Concept, application design documentation, a test plan, and a supporting presentation to the project sponsor and course tutor. Lastly, in the third sprint, the team will conclude development and deploy the software. They will have a stand-up meeting once a week where the team will discuss project progress and any blockers.

# 2 General Description

## 2.1 Function and purpose

The system must be able to display the differences between ClickHouseDB’s column-orientated format and a traditional database’s row-orientated format using a line plot. In addition, the application could also display this information through geo-heatmaps or data analyses using Snowflake and Data Dog.

## 2.2 Environment

The application will be written using Python within a virtual environment. It will primarily be developed on Windows and Apple iOS operating systems, and will be used by the engineers and customers of Rockstone Data. It must be hosted using Docker Compose containers during development, however may later be deployed using Amazon Web Services EC2.

## 2.3 Relation to other systems

The application will provide and receive data from ClickHouseDB and Postgres. The two databases shall be hosted by separate Docker containers. 



# Record of Changes

29/01/2024 - Original requirements document written

01/02/2024 - Content added to GitHub wiki