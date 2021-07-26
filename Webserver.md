# Current Implementation

![](https://i.imgur.com/CkqxcHz.png)

## Object Classes

| Name | Description |
| :-- | :-- |
| AnnotationFrame | (Not used) |
| Models | (Not used yet) Created for storing model content eventually (most likely as a compressed package). |
| Scene | All saved scene information serialized as jsons. |
| Session | A record of every online session that logged into the parse server. |
| User | Stores user account entries. |

## POST Commands

| Subdirectory | Description |  
| :-- | :-- |  
| `/createUser` | Creates a user account entry. |
| `/feedback` | Handle user feedback. |
| `/modelrequest` | Handle a request by user for a model to be added. |
| `/login` | Provide user id and email for the associated credentials. |
| `/loadscene` | Provide the scene with the associated id.  |
| `loadscenes` | Provide all scenes accessible with the user id. |
| `/savescene` | Save the serialized scene to the parse server. |
| `/deletescene` | Delete the scene with the associated id from the parse server. |


# Parse Platform Resources

| Name | Link |
| :-- | :-- |
| Server Guide | http://docs.parseplatform.org/parse-server/guide/ |
| Server Development | https://docs.parseplatform.org/parse-server/guide/#development-guide |
| JS Guide | https://docs.parseplatform.org/js/guide/ |
| JS: Handling files/binary content | https://docs.parseplatform.org/js/guide/#files | 
| Parse Server Example | https://github.com/parse-community/parse-server-example | 



