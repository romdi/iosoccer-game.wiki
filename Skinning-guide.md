# Team kit

## Files
* `iosoccer\materials\models\player\custom\teamkits\{team}_{kit}_{author}`: Path to the team kit
* `keeper.vtf`: Keeper texture
* `kitdata.txt`: Metadata
* `outfield.vtf`: Outfield texture
* `teamcrest.vtf`: Team crest texture
* `shirt_and_shorts_front_number_atlas.tga [optional]`: Custom font bitmap for shirt and shorts front number
* `shirt_and_shorts_front_number_atlas.txt [optional]`: Custom font atlas for shirt and shorts front number
* `shirt_back_name_atlas.tga [optional]`: Custom font bitmap for shirt back name
* `shirt_back_name_atlas.txt [optional]`: Custom font bitmap for shirt back name
* `shirt_back_number_atlas.tga [optional]`: Custom font bitmap for shirt back number
* `shirt_back_number_atlas.txt [optional]`: Custom font bitmap for shirt back number

## kitdata.txt example

Folder: `iosoccer\materials\models\player\custom\teamkits\superstars_away1718_nicelad`
```
KitData
{
    Name			"Away 17/18"
    Author			"Nicelad"
    Tags			"Summer League 17, competition"		// [Optional] Separate tags by commas

    PrimaryColor 		"88 191 217 255"			// Red Green Blue Alpha
    SecondaryColor 		"255 255 255 255"

    Team
    {
        Code 			"STARS"
        ShortName 		"Stars"
        LongName 		"Superstars"
        IsClub 			1					// 0: National team | 1: Club
        IsReal 			0					// 0: Team really exists | 1: Made up team
        FifaCountryCode 	"ENG"					// [Optional] Home country of the club
    }

    Outfield
    {
        HasCollar		1					// [Optional] 0: Collar mesh off | 1: Collar mesh on

        ShirtName
        {
            FillColor 		"0 0 0 255"			
            OutlineColor	"255 255 255 255"
            HorizontalOffset 	0					// -: Move name left | +: Move name right
            VerticalOffset 	0					// -: Move name down | +: Move name up
        }

        ShirtBackNumber
        {
            FillColor 		"0 0 0 255"
            OutlineColor	"255 255 255 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }

        ShortsNumber
        {
            IsOnRightLeg	0
            FillColor 		"255 255 255 255"
            OutlineColor	"255 255 255 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }

        ShirtFrontNumber						// [Optional] Usually only for national teams
        {
            FillColor 		"0 0 0 255"
            OutlineColor	"255 255 255 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }
    }
    
    Keeper
    {
        HasCollar	        1
        
        ShirtName
        {
            FillColor 		"0 0 0 255"
            OutlineColor	"0 0 0 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }

        ShirtBackNumber
        {
            FillColor 		"0 0 0 255"
            OutlineColor	"0 0 0 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }

        ShortsNumber
        {
            IsOnRightLeg	0
            FillColor 		"0 0 0 255"
            OutlineColor	"0 0 0 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }

        ShirtFrontNumber
        {
            FillColor 		"0 0 0 255"
            OutlineColor	"255 255 255 255"
            HorizontalOffset 	0
            VerticalOffset 	0
        }
    }
}
```

# Textures

To edit the textures use Photoshop or any other software that can properly handle .psd files (GIMP might have issues with it).

Use [VTFEdit](http://nemesis.thewavelength.net/index.php?c=238#p238) to convert your textures to VTF.

## All

**Import settings:**

![](http://i.imgur.com/xYEgP14.png)
![](http://i.imgur.com/zRdgOGj.png)

## Kit

**Template:** https://drive.google.com/file/d/0B7WcU1X8aDdlS0Vscl8wVE5DYWs/view?usp=sharing

**Source format:** 24 bit .tga (RGB, 3 channels)

**Import settings:**

![](http://i.imgur.com/u8kMkYk.png)

## Team crest

**Template:** Visit a team's Wikipedia page to get a high quality team crest like [this](https://en.wikipedia.org/wiki/FC_Bayern_Munich#/media/File:Logo_FC_Bayern_M%C3%BCnchen.svg)

**Source format:** 32 bit .tga (RGB + Alpha, 4 channels)

**Import settings:**

![](http://i.imgur.com/wocKkrs.png)

**VTF flags:**

![](http://i.imgur.com/nnvstyq.png)

## Shoes

**Template:** https://drive.google.com/file/d/0B7WcU1X8aDdlZkhVdUV4RHUtWGM/view?usp=sharing

**Source format:** 24 bit .tga (RGB, 3 channels)

**Import settings:**

![](http://i.imgur.com/Jc3jynE.png)

## Keeper gloves

**Template:** https://drive.google.com/file/d/0B7WcU1X8aDdlRzBpZ1huejZ0ZEU/view?usp=sharing

**Source format:** 24 bit .tga (RGB, 3 channels)

**Import settings:**

![](http://i.imgur.com/Jc3jynE.png)

# Model Viewer

Model viewer is a really useful tool to view your created skins on the IOS model.

![](http://i.imgur.com/QSMEq2v.png)

Setting up model viewer is simple following [these easy steps.](https://github.com/iosoccer/iosoccer-game/wiki/Setting-Up-Model-Viewer-for-IOS)


# Kit name and number fonts

You can create a font atlas texture to use a custom typeface on your kit.

## Tool

Download and install version 1.13 of AngelCode's Bitmap Font Generator at http://www.angelcode.com/products/bmfont/.

## Configuration
Download and extract the configuration files at https://drive.google.com/file/d/0B7WcU1X8aDdlU1Z6WFZ3ZkFROEE/view?usp=sharing.

## Workflow
1. Open Bitmap font generator
1. Menu: Options → Load configuration -> name.bmfc (or number_back.bmfc or number_front.bmfc):
 * Automatically sets the legal characters for the name or number
1. Menu: Options → Font Settings:
 * Select your font here and play around with the height and outline thickness settings
1. Menu: Options → Visualize:
 * Preview the font characters
1. Menu: Options → Save configuration as...:
 * Save your font settings
1. Menu: Options → Save bitmap font as...:
 * "shirt_back_name_atlas" for name fonts
 * "shirt_back_number_atlas" for back number fonts 
 * "shirt_and_shorts_front_number_atlas" for shirt and short front number fonts
1. Rename the ".fnt" file extension to ".txt" (e.g. "shirt_back_name_atlas.fnt" → "shirt_back_name_atlas.txt")
1. Remove the "_0" part of the ".tga" (e.g. "shirt_back_name_atlas_0.tga" → "shirt_back_name_atlas.tga")
1. Copy the generated ".fnt" and ".tga" files to your team kit folder (next to kitdata.txt)

**Important:** If the program generates more than one ".tga" file (e.g. "_1.tga"), you have to increase the width and/or height of the exported ".tga": Menu: Options -> Export options

## Info
name.bmfc:
 * For the name on the back
 * Allowed characters: Basic Latin, Latin-1 Supplement and Latin Extended-A (see [here](https://en.wikipedia.org/wiki/Latin_script_in_Unicode))

number_back.bmfc:
 * For the number on the back
 * Allowed characters: 0-9

number_front.bmfc:
 * For the number on the shorts and shirt front
 * Allowed characters: 0-9