`### Main screen (packs)`
`https://live.medito.app/api/pages/packs`
`- data->content->title:String Page title (not used yet)`
`- data->content->items[]->`
      `item_type: String - "folder", "session", "text" or "daily")  This determines which screen to open in the UI. The API call is always the same. 'daily' should also open session options screen but`
      `display: boolean - true if tile should be displayed in list`
      `override_data: boolean. if true, should use item_title & item_subtitle. if false, use item_path[0]->text and item_path[0]->info`
      `item_title: String (see override_data)`
      `item_subtitle: String (see override_data, if "", hide subtitle view in UI)`
      `item_path[]: Array, only contains one item`
          `-> text: String (see override_data)`
          `-> info: String (see override_data, if "", hide subtitle view in UI)`
          `-> link: String - check item_type and pass to endpoints below`
      `item_cover[]: Array, only contains one item`
          `-> url: String - url for pack image`
          `color_primary: String - tile main colour (bg) #AARRGGBB (if "", use #FFFFFFFF (white))`
          `color_secondary: String - tile second colour (font) #AARRGGBB (if "", use #00000000 (black))`
`-------------------------------`
`### Folder Screen`
`https://live.medito.app/api/{link from above, which should include "/pages/"}`
`- data->content->title:String - Folder title (text on App Bar)`
`- data->content->subtitle:String - Folder subtitle (not used yet)`
`- data->content->items[0]->`
      `item_type: String - "folder", "session", "text" or "daily"`
      `display: boolean - true if item should be displayed in list`
      `override_data: boolean. if true, should use item_title & item_subtitle. if false, use item_path[0]->text and item_path[0]->info`
      `item_title: String (see override_data)`
      `item_subtitle: String (see override_data. if "", hide subtitle view in UI)`
      `item_path[]: Array, only contains 1 item`
          `-> text: String (see override_data)`
          `-> info: String (see override_data. if "", hide subtitle view in UI)`
          `-> link: String - id to pass to endpoint (check item_type to know which one)`
      `item_cover[]: Array, only 1 item (if empty, hide image view in UI)`
          `-> url: String - url for pack image`
`-------------------------------`
`### Session Options Screen`
`https://live.medito.app/api/{link from above, which should include "/pages/"}`
`- data->content->`
    `title:String - Session title (text on App Bar)`
    `description:String - HTML that should render on the front end`
    `author: -  String Pass through to player screen. (empty or null, hide field) HTML`
    `color_primary: String - main colour (gradient, cover image bg and play button) #FFRRGGBB (if "", use #FFFFFFFF (white)) - used on the player screen`
    `color_secondary: String - second colour (colour of icon on play button) #FFRRGGBB (if "", use #00000000 (black)) - used on the player screen`
      `cover[0]-> (only 1 item)`
        `-> url: String - url for pack image`
    `files[] (many items)`
        `-> info: String- Comma separated attributes for this file, in form "voice,length-hh:mm:ss"`
                       `- voice and length used on this screen`
        `-> url: String  - url of audio mp3`
    `background_sound: Boolean - If true, call endpoint to get bg music. If false, hide bg music row`
`-------------------------------`
`### Background sounds:`
`https://live.medito.app/api/pages/backgroundsounds/files`
`- data[] (array for each sound)`
  `content->title: Name of the background sound`
  `url: url of audio file`
`-------------------------------`
`### Text Screen:`
`https://live.medito.app/api/{link from above, which should include "/pages/"}}`
`- data->content->`
    `title: String - Article title (text on App Bar)`
    `body: String - Markdown article text body (Not ready yet)`
`-------------------------------`
`### Daily Meditation:`
`(exactly the same as a normal session)`