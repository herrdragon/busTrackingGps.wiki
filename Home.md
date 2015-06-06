Welcome to the busTrackingGps wiki!

# Components

1) GSM tracker

# Enclosure

1) For on top of roof

# Solar Panel

1) For placing tracker on top of roof



# Links

1) [http://codeformiami.org/events/projects/transportation.html](http://codeformiami.org/events/projects/transportation.html)  
2) [http://www.qtrandev.com/transit/](http://www.qtrandev.com/transit/)  
3) [http://miami-transit-api.herokuapp.com](http://miami-transit-api.herokuapp.com)  
4) [https://github.com/CyberStrike/miami-transit-api](https://github.com/CyberStrike/miami-transit-api)  
5) [http://miamidade.gov/transit](http://miamidade.gov/transit)  

# Hardware and existing components .

We were thinking of making an Arduino GPS with Cell GSM hardware board . Rumor has it that about 10 % of Miami buses have real time location information online  with API that is good for open source data . We were  thinking of making an Arduino GPS & Cell GSM phone module to load on the buses . It seems that perhaps the remaining majority (90% of ) buses _already_ have GPS and internet onboard as 
Automatic Vehicle Location  or "AVL" systems.  See links for Miami like 
[AVL ]( https://www.miamidade.gov/DPMww/ProcurementNAS/pdf_files/RFP808/Contract_808_Ex_8-Price_Schedule_8-9-13.pdf ). 


The API for these may not be proper or may be proprietary so these buses may not report location information to internet. The format for live data or Real Time bus location data may not exist for a open source and/or Google format.  Montreal , (NYC)[https://github.com/camsys/onebusaway-nyc]  , and many other systems exist for translating AVL data to such appropriate open source formats.  

New buses may have location and internet connections with these AVL systems. Miami status TBD for most (90%? ) of bus routes .  . So one theory would be to use existing hardware that is already onboard buses. Else - if no hardware is onboard , then this  Arduino with GPS and GSM/Cell/internet connection is needed to be a source of bus location data 
