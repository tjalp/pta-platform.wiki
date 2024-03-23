# PTA Platform Wiki

## Back-end API Endpoints
All API endpoints are prefixed by `/api`, so if you want to request a PTA with ID 0, use `/api/pta/0`.

Endpoint | Method | Input (if applicable) | Description
---|---|---|---
`/auth/signup` | `POST` | A `User` | Creates a new `User` and returns it
`/auth/login` | `POST` | A `User` (only abbreviation and password are read) | Logs in with the specified abbreviation and password and sets a cookie if successful
`/pta/{id}` | `GET` | | Returns the PTA with the corresponding ID
`/pta/{id}` | `DELETE` | | Deletes the PTA with the corresponding ID
`/pta/{id}` | `PUT` | PTA | Replaces the PTA with the corresponding ID
`/pta/{id}/export` | `GET` | | Returns an excel file of PTA with the corresponding ID
`/pta/create` | `POST` | PTA | Creates a new PTA (with a randomized ID if not specified)
`/pta/search` | `GET` | | Returns the PTAs which match the query. `/pta/search?level=6 VWO` returns all PTAs in 6 VWO
`/pta/all` | `GET` | | Returns all PTAs
`/pta/upload` | `POST` | A `.xlsx` file | Imports the .xlsx file and puts it into the database
`/user/{id}` | `GET` | | Returns the user with the corresponding ID
`/defaults/tools` | `GET` | | Returns the default tools
`/defaults/tools` | `POST` | Array of `string` | Adds the array of tools to the default tools and returns **all** default tools
`/defaults/tools` | `PUT` | Array of `string` | Sets the default tools to the array and returns them
`/defaults/subjects` | `GET` | | Returns all subjects
`/defaults/subjects` | `POST` | Array of `Subject` | Adds the array of subjects to the subjects and returns **all** subjects
`/defaults/subjects` | `PUT` | Array of `Subject` | Sets the subjects to the array and returns them
`/defaults/types` | `GET` | | Returns the default types
`/defaults/types` | `POST` | Array of `string` | Adds the array of types to the default types and returns **all** default types
`/defaults/types` | `PUT` | Array of `string` | Sets the default types to the array and returns them
`/defaults/periods` | `GET` | | Returns an array of `Period`
`/defaults/periods` | `PUT` | Array of `Period` | Sets the array of `Period` to the supplied array
`/defaults/durations` | `GET` | | Returns the default durations
`/defaults/durations` | `POST` | Array of `int` | Adds the array of durations to the default durations and returns **all** default durations
`/defaults/durations` | `PUT` | Array of `int` | Sets the default durations to the array and returns them
`/defaults/cohorts` | `GET` | | Returns the default cohorts
`/defaults/cohorts` | `POST` | Array of `string` | Adds the array of cohorts to the default cohorts and returns **all** default cohorts
`/defaults/cohorts` | `PUT` | Array of `string` | Sets the default cohorts to the array and returns them