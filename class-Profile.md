# Profile
##Description
This class stores information about player's progress and statistic. At the start of the app, it should load from file number of last opened level, amount of killed enemies, deaths, money and other statistic.After end of each level, it saves all information in file. It is singleton.

## Class members

    static Profile * getInstance();
    int getLastLevel();
    void setLastLevel(int number);
    void setFrags(int number);
    int getFrags();
    void setMoney();
    int getMoney();
    ...
   