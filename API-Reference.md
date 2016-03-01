**Note:** For a brief "Getting started" introduction to the API, including authentication, see [this introduction](https://github.com/BluePosition/ApiSamples/wiki/)

**Note:** This document is work-in-progress. Not everything is documented yet, but check back frequently to see the latest information.

All our APIs are REST APIs which means that you can query the resources using the standard HTTP verbs like GET, PUT, POST and so on.
We generally use and **ID for identification of the resource**. For example, if you would want to GET the presence of a Contact you need to first query the Contacts API to get a list of Contacts, including their IDs and the GET the Presence by using the Contact ID to query the Presence API.

 