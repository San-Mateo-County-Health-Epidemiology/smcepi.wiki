## Background
The `extrafont` package enables the use of Arial and Georgia in R but it doesn't automatically allow us to use Trade Gothic Next Rounded. You need to do a few things to the configuration of your computer to make this possible. The steps are below and in the `adding_trade-gothic_to_R` script.

## Enabling Trade Gothic Next Rounded on your computer 
You only need to do this once per computer. 

1. Open `C:\Windows\Fonts` and see if Trade Gothic Next Rounded is there (it likely is not). If it is, skip to the code. Otherwise go to step 2.
2. Open C:/Users/<username>/AppData/Local/Microsoft/FontCache/4/CloudFonts and find Trade Gothic Next Rounded. 
3. Open the Trade Gothic Next Rounded folder.   
- If the Trade Gothic Next Rounded folder is not there, open a Microsoft application and access Trade Gothic Next Rounded in that application. Then go back and you should see the folder. 
4. In the folder there should be at least one .ttf file. Open the .ttf files until you find the one for Trade Gothic Next Rounded (the other files in there are for the bold, italic, etc versions). Manually rename the .ttf file to "TradeGothicNextRounded" (this is the string you'll search for in the `font_import(pattern = "")`). 
5. Open the file you renamed and click "install" in the upper left corner.
6. Go back to C:/Windows/Fonts and verify Trade Gothic Next Rounded is there

## Enabling Trade Gothic Next Rounded in R
From R, run this code: 
`font_import(pattern = "TradeGothicNextRounded")`

Respond `y` to the prompt. Then you should see something that looks like this: 

![image](https://github.com/San-Mateo-County-Health-Epidemiology/OEE-Style-Guide/assets/42222436/e7db6ff7-75d6-4ac6-982a-3d8d24e39ab7)

You can verify it worked, by running this code:
```
library(ggplot2)
ggplot(mtcars, aes(mpg, wt)) +
  geom_point() +
  labs(title = "Testing Trade Gothic") +
  theme(plot.title = element_text(family = "Trade Gothic Next Rounded", face = "bold", size = 24, hjust = 0))
```