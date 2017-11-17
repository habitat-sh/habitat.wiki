# Troubleshooting Builder Services

This document serves as a guide to troubleshooting Builder services in the production environment.

It is assumed that the pre-requisites outlined in the [On Call Engineering Duties](https://github.com/habitat-sh/habitat/wiki/On-Call-Engineering-Duties) document have been met - eg, access to the dashboards, ability to ssh into the services nodes, and familiarity with making SQL queries on the databases, etc.

It is also assumed that the Known Issues that are called out in the On Call Engineering Duties doc have been checked and resolved - this document will not duplicate those issues.

***PagerDuty alert? Stay Calm, See the [Common Issues](#common-issues) section below***

## Assessing System Health

### Datadog dashboard

The Datadog dashboard [Live Builder Job Status](https://app.datadoghq.com/screen/221275/live-builder-job-status) is generally the first thing to look at - if the system is running correctly, there will be build events that will flow through the dashboard, with both Completed and Failed build events that can be seen.

As a baseline or to check a repro, you can kick off a test build (eg, core/testapp) from the Habitat depot web site and then watch it getting Dispatched and then Completed in the Datadog dashboard. 

### Sumologic logs

The Sumologic logs are another easy way to check the build system health. Check the `Live Workers` query to get a view of the build status from the build workers.

## Assessing Job Server Health

## Assessing Worker Health

## Tracking job state in the Job Server DB 

## Common Issues

### Stalled Builds









