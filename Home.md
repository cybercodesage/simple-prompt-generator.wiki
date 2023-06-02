# Simple Prompt Generator
This Python-based project generates prompts for AI image generation projects like DALL-E and Stable Diffusion.

## Getting Started
### Requirements
The only requirement for running this project is Python 3.x. No additional packages are necessary.

### Setting up the Project
* Template Files: Create your template files which must be text (.txt) files containing a single-line template string. You can use multiple template files. The templates should be placed in the ./templates directory.
* Data File: The data for replacing keywords in templates should be stored in a JSON file named _data.json located in the ./data directory.

### Running the Project
You can run the project using the command python main.py. The script accepts two optional arguments:

* --move-generated: If this argument is used, the template files will be moved to the ./generated_templates directory after the prompts have been generated.
* --prompt-count-multiplier: This argument specifies the multiplier for the number of prompts generated. It accepts an integer value and defaults to 1 if not specified.
* --max_prompt_count: Maximum prompt count per output prompt file. The output files are splited if total number of prompts exceeds this number. It accepts a positive integer value and defaults to `1000` if not specified.

## Understanding the Project
### Keywords
There are two types of keywords:
* Main Keywords: These are enclosed with the character # (for example, #simple-action#), and each combination of Main Keywords generates a unique prompt.
* Random Keywords: These are enclosed with the character % (for example, %artist%). Random Keywords are replaced randomly within each generated prompt.

### Output
The generated prompts are stored in a file located in the ./prompt_files/ directory. The filename includes the Main Keywords, Random Keywords, and a timestamp.

## Examples
If you have a template file with this content:
"a painting of a valley by %artist%, trending on #art-site#, #time-of-day#"

And your _data.json contains:
{
    "artist": ["Brent Heighton", "Brian Donnelly", "Bridget Riley", "Diego Fazio", "Diego Rivera"],
    "art-site": ["ArtStation", "Artsy"],
    "time-of-day": ["morning", "noon", "night"]
}

Running python main.py --prompt-count-multiplier 3 will generate 2x3x3 prompts.