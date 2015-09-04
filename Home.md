# A Framework to Develop Applications Performed to the Digital Advertising World

***The AppFramework provides a full set of libraries to build applications fast and efficiently. This framework has a complete set of tools to connect applications with different analytical platforms like Google Analytics and Adobe Reports and Analytics and installs tags of a great variety of advertising platforms. This document explains in detail this framework giving concepts about app building standards and digital marketing approaches to measure the data that can help to take business decisions in order to maximize the effectiveness of the investment in online advertising.***
***

## The Online Marketer's Objective

The amount of the investment in digital advertising of the companies has been increasing exponentially the last years; the reason: this kind of advertising can be measured and that metrics could be transformed in KPIs to help to reach their business objectives. 

The real objective of the digital marketers is to maximize the effectiveness of their digital campaigns minimizing the amount of the investment, this objective can be reached measuring the user behavior into the company's Web Sites. To measure the digital advertising campaigns the marketers must ask the IT area to install conversion tags, remarketing tags, analytics platforms tags. This can make the process to install and remove tags a headache to the IT and the digital marketing people. 

The problems about installing and removing tags can be minified installing a tag manager, but this can represent another problem because of the compatibility between the advertising competitors, for example: The company A provides their Tag Manager but also has an advertising platform that you are using but you want to install other tags of the advertising platform B, this creates a competition between the two platforms giving the advantage to the company A.

## The IT manager's objective

The IT manager have limited resources and want to minify the impact of new requirements that can consume a huge amount of man hours to solve it. In some cases the developers does not understand completely how to install a tag and where and does not have the perspective of the marketer about it. 

With the AppFramework the developer can build landing pages, web forms and online applications in a short time, and the process to install a tag will be easy for he.

## How to measure your digital campaigns
The correct measurement of digital campaigns, is more than install tags from many different media and advertising platforms, is all about strategy. Before implement any campaign you should think about how to prepare your landing pages to verify if a lead is provided by a digital campaign or if is an organic lead. 

If you implement many different campaigns in different advertising platforms with the same destiny URL could be difficult for your developers to know the source of a lead. In order to make recognizable the source, you should implement a campaign variable in the URL. We recommend to use a variable with the following structure:

***variable = campaign name + media + media detail + product***

This variable should be sent to your company (or client) system, we recommend to your developers add three fields to the table of leads: media, media detail and description. These fields will be very important to know the last source and also to know the last four sources of a lead.

### Sources of a lead
The sources of a lead can be as many as campaigns you implement to catch qualified registers to your company, but you want to know the last source and the history of campaigns that catched the opportunities of conversion: 

![Sources of a lead](http://labs.avilanpardo.com/images/media.png)

The advertising platforms usually stores a cookie in the client side to measure their behavior and know if converts in a lapsus of 30 days, in other words if the user comes to your landing page from one or your campaigns but not convert and other day converts, this register is counted as a lead for the advertiser. 

Is necessary to follow the behavior of your campaigns on the user side, to create a well performed attribution model and know what platform is more effective and take the best decisions to make very productive investments to increment your ROI.  

### Media and user behavior measurement
Your landing pages must be prepared to measure the user behavior and the digital campaigns that provides the qualified traffic and leads. This measurement should comes from three different sources: 
Your media advertising providers: They provide their internal results based on their measurement tags
Your internal system: Provides the real results based on their internal database of leads
Your analytics platform: Provides the user behavior measurement and a second evidence of the leads sources

### Media advertising providers
Many of the media purchases are based on results (pay per acquisition), to understand this campaign behavior and detect any anomaly with the advertising report vs your company system and your analytics system is necessary that your developers follow the steps:
* Installs the AppFramework Ads libraries
* Activate the Google Analytics behavior registering your analytics ID. If you have Adobe Reports and Analytics activate the behavior registering the registering your suite ID
* Register the variable implemented on your destiny URLs, and activate the Campaign Monitor
* Register your tags on the TagsModel and activate the TaggingEngine
* Report to your system the media, media detail and description provided by the Campaign Monitor
* Dispatch the conversion tags using the Tagging Engine

At the end of this document we provide an example of implementation of a basic form using the AppFramework libraries to measure digital campaigns, user behavior and dispatch events to Google Analytics and Adobe Reports and Analytics. 

### Your internal system
To measure your campaigns and know what is more effective in order to achieve your company business goals, is recommendable to add three more fields in your internal database:
* Medium
* Medium Detail
* Description

This fields will help you to find very relevant information about how to leverage the performance of your digital advertising campaigns and build your attribution model.

***

## AppFramework
The AppFramework provides a full set of JavaScript libraries that can be used to build dynamic web applications, improve the performance of an existent web site, connect with analytics platforms, install tags of advertising platforms and connect with third parties platforms. The AppFramework has the following structure:

**Framework directory:**
* Ads: Provides all the functionality to connect with analytics platforms, install digital advertising tags, implements the CampaignMonitor cookie manager and the TagsManager Engine
* Business: Provides a subset of libraries to load external data sources and connect with server services
* Control: Centralize the AppFramework events, provide a central methods to dispatch and add listeners
* Extensions: Has a subset of libraries to provide additional functionality to the Framework. the unique extension included in this version it the Sales Force Exact Target Extension
* Interface: Provides the functionality to create DOM elements dynamically
* Models: Centralizes information of the application
* Utils: Additional libraries to perform logic to be used for the different packages of the AppFramework

