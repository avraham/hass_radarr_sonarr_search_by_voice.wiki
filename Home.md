Welcome to the hass_radarr_sonarr_search_by_voice wiki!

## How to choose a profile_id value?
You can run the following on the command line. It will return an array of your radarr movies with several values, like "qualityProfileId", just copy the integer value of a movie that has the profile you use.

`curl -X GET "http://localhost:7878/api/v3/movie?apiKey=API_KEY_HERE" -H "accept: application/json"`

Make sure to replace the host with your IP and API_KEY