## Installation
Information about getting started with the project can be found in the project readme


## Data sources for the app
The IOS app reads in data that is collected from a remote server listening for mermaid observations when they surface.  There are two URLs used in the app to access this data, and these urls are stored in the source.plist. URL_ONE provides access to all the past observations for a single instrument, while URL_ALL retrieves the most recent observations for each of the floats. 


Each observation is a row containing 10 columns from left to right. These columns are:
- Name of the instrument that recorded the observation
- Date at which the observation was recorded
- Latitude of instrument at time of observation
- Longitude of instrument at time of observation.
- Horizontal dilution of precision for latitude.
- Vertical dilution of precision for longitude
- Battery level of instrument in millivolts
- Internal pressure of instrument in Pascals
- External pressure during observation in millibars.



## Screen Architecture
![Screen Layout Image](https://drive.google.com/file/d/12ei4W2F4QjwLmDx30KfJgd10hPB1c0oZ/view?usp=sharing)

## File Structure

<table>
<thead>
<tr>
<th>File</th>
<th>Folder</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
|Folder|File|Description|
|:-----|:-----|:-------|
|Models|DataUtility*|This file handles the data from the MERMAID server. Fetches the data for each instrument and stores it as FloatData objects to be displayed on the map|