# [1] Introduction

Adam helps users detecting possible entry points where the huge fluctuation happens in the market. Once these entry points detected, Adam would tell users from the left-top side panel in the mql5 terminal and their phones.

## [1.1] Introduction Into Details-Settings (Options)

Please read this paragraph with the gif url below, [[https://media.giphy.com/media/sVR3u3kbvvLhqZPB6v/source.gif](https://media.giphy.com/media/sVR3u3kbvvLhqZPB6v/source.gif)]. Before turning on Adam, you need to check some settings. Open up the Options dialog, then check these two tabs, Expert Advisors and Notifications.

In the Expert Advisor tab, add two urls into the Web Request List, http://zfold.net and “zfold.net” then click the check box.In the Notifications tab, do make sure the two check boxes checked and your MetaQuoteIs Id typed in. Click the “OK” button after the above things done.

## [1.2] Introduction Into Details-Settings (Adam)

Please read this paragraph with the gif url below, [[https://media.giphy.com/media/2cqz7U9DEh386RZbGJ/source.gif](https://media.giphy.com/media/2cqz7U9DEh386RZbGJ/source.gif)]. Before turning on Adam, you need to check some settings. Open up the Adam dialog then click the Inputs tab. You could adjust the sensitivity of Adam by changing the Input_Chg_Rate. The smaller the value the more sensitive would Adam be, vice versa clear. You could adjust the timer interval by changing the Input_Timer_As_Ms. It’s counted in milliseconds (1000 ms = 1s). In the Adam Trial Version, only EURUSD symbol is available. Adam Trial Version would be auto-shut down once it's attached to any other symbols rather than EURUSD.

## [1.2] Introduction Into Details-Panel/Chart/Notice

Please read this paragraph with the gif url below, [[https://media.giphy.com/media/RBjWrMsTnGG6usbpHB/source.gif](https://media.giphy.com/media/RBjWrMsTnGG6usbpHB/source.gif)]. After Adam turned on, you could see something like [PIC-1].  For the left-top side panel, read the following content.

*********************************

EURUSDXXX => Currency Symbol

SELL/BUY TREND => Down/Up Trend

PMH Price => Predicted Max High Price

PML Price => Predicted Max Low Price

Curr Price => Current Price

PM Profit (0.01 vol) => Predicted Max Profit (0.01 Volume) In USD

*********************************

For the chart, read the following content.

*********************************

Green Bar => Down (Sell) Trend

Grey  Bar => None Trend

Red Bar =>  Up (Buy) Trend

*********************************

Once an huge fluctuation detected, Adam would tell you from the panel and phone notifications simultaneously .

 

# [2] Core Concepts

To be brief, Adam mainly uses these concepts (deviation, distribution, possibility) to determine if the prices given are close or spread out. If the latter one, the huge fluctuation happens.

