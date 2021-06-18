**Unity College Modules used:**   
**Unity College Subsystem:** xLinked in plastic from repo: UC_UnitySubsystem   
**Module Namespace:** UCS   

## Authoring  

| | |
| :-- | :--|
| **Elements** | Base components for any authorable objects that are used with 3D Authoring. |
| **Movable** | Scripts for defining functionality for moving or rotating authorable objects. |
| **UI** | Scripts related to the UI used for selecting and customizing authorables. These are related to: editing, preview, and general menus. |

## Interactions  

| | |
| :-- | :--|
| **Annotations** |
| **Grabbables** |
| **Highlights** |
| **Slots** |

## Player  

| **PC** | |
| :-- | :-- |
| **Desktop_UI** |
| **Instructions_PC** |
| **Player_PC** |

**AlwaysFaceCamera:** Script used for annotations to have their panel face the player always.

## Scrutiny  
Contains all the singleton managers, base class, and web server interfacing for the application.

| | |
| :-- | :-- |
| **Library** | Used as a registry for all known available rooms, models and annotations to use. |
| **Manager** | Main managing object for the 3D Authoring experience. |
| **JsonUtils** | Contains the json base classes used to represent the major authorable classes in serialized form, and utilities for handling json. |
| **ParseClient** | Contains the static class interface used to handle http rest communication between the unity client and parse web server. |
| **ScrutinyMono** | Base class for authorables and annotations. |

## Underwater  

## Utils  
Third-party scripts not part of major asset package.

| | |
| :-- | :-- |
| **FPSWalkerEnhanced** | Seems to be a better character controller (Not Used currently, but has residual code...) |
| **PrefabLightmapData** | Used to bake lightmap data into prefabs instead of a scene. |
| **SmoothMouseLook** | Used with Instructions_PC, directs the players mouse to the targets setup in scripts. |
| **TextureScroll** | Not used. |