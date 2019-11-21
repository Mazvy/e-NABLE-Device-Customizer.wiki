If you want to add your own device to the customizer or want to contribute by "assembling" one in a 3D environment - everyone is welcome to join. The process is fairly straightforward, it just might take some time to "assemble" the pieces.

### Assembling the device

Make sure the device is assembled to match how it would look like in real life. If your device has parts that need to be thermoformed after printing - create a representation of how that part will look like as best as you can. The model does not have to be perfect, but it should visually look as close as possible to the thermoformed part.

[[images/1.png]]

### Grouping parts

To reduce the amount of complexity involved when customizing a device, group parts together, for example all fingertip parts should be grouped together, pins for the same parts, etc.

[[images/2.png]]

### Exporting

Export the parts in .stl format making sure to export in groups if necessary. Try to keep the file sizes small without sacrificing the quality too much. 

[[images/3.png]]

### JSON configuration file (not required)

Every device needs to have a configuration file in order to work in the customizer, however it is not required when submitting a new device. Here's an example configuration file

```yaml
{
    "name": "e-NABLE Phoenix Hand v2",
    "id": "enable-phoenix-hand-v2",
    "offsets": {
        "position": [0, 0, 13],
        "rotation": [0, 0, 0],
        "scale": 0.25
    },
    "priority": 1,
    "thumbnail": "img.jpg",
    "description": "by <a href=\"https://www.thingiverse.com/thing:1453190/\" target=\"_blank\">EnableCommunityFoundation</a>",
    "files": [
        { "file": "palm.stl", "title": "Palm" },
        { "file": "knuckles.stl", "title": "Knuckles" },
        { "file": "fingertips.stl", "title": "Fingertips" },
        { "file": "knucklePins.stl", "title": "Knuckle pins" },
        { "file": "fingertipPins.stl", "title": "Fingertip pins" },
        { "file": "gauntlet.stl", "title": "Gauntlet" },
        { "file": "wristCaps.stl", "title": "Wrist caps" },
        { "file": "wristPins.stl", "title": "Wrist pins" },
        { "file": "gripperBox.stl", "title": "Gripper box" },
        { "file": "swivel.stl", "title": "Swivel" },
        { "file": "clip.stl", "title": "Clip" }
    ],
    "presets": [{
            "title": "Default",
            "image": "default.png",
            "colors": ["#2844ab", "#2844ab", "#171717", "#171717", "#171717", "#2844ab", "#2844ab", "#171717", "#171717", "#2844ab", "#2844ab", "#555555"]
        },
        {
            "title": "Iron Man",
            "image": "ironman.png",
            "colors": ["#b42828", "#ffd700", "#b42828", "#ffd700", "#ffd700", "#b42828", "#ffd700", "#b42828", "#ffd700", "#b42828", "#ffd700", "#555555"]
        },
        {
            "title": "Batman",
            "image": "batman.png",
            "colors": ["#161616", "#ffff36", "#161616", "#ffff36", "#ffff36", "#161616", "#ffff36", "#161616", "#ffff36", "#161616", "#ffff36", "#555555"]
        },
        {
            "title": "Superman",
            "image": "superman.png",
            "colors": ["#0060aa", "#e20025", "#0060aa", "#e20025", "#e20025", "#0060aa", "#e20025", "#0060aa", "#e20025", "#0060aa", "#e20025", "#555555"]
        },
        {
            "title": "Monochrome",
            "image": "monochrome.png",
            "colors": ["#eaeaea", "#171717", "#eaeaea", "#171717", "#171717", "#eaeaea", "#171717", "#eaeaea", "#171717", "#eaeaea", "#171717", "#555555"]
        }
    ]
}
```
**name** `string`

Name of the device, used in the menu

**id** `string`

Used as a slug in the URL when linking to the device

**offsets** `object`

Adjustments to the position and size of the device in the customizer.

**priority** `integer`

Certain devices are more used by the community than other and must be shown first. The lower the `priority` integer, the higher up it will be in the list.

**priority** `string`

Thumbnail of the device (no need to provide)

**description** `string`

Link to the original author

**description** `object`

Files for the device in order they will appear in the customizer. 

**presets** `object`

Color presets for the device.

### Uploading your device

You can either submit a pull request or email me directly at enable@bymu.eu