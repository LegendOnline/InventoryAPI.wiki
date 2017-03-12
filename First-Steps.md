You don't want to read all these Pages ? GOOD!<br>
This is the perfect Page for you.<br>
I will try to quickly sum up how to create an working, good looking inventory in a few lines of code!<br>

##This is what we want to achieve:
![](https://www.dropbox.com/s/o7o4854bv1qycge/2017-03-12_23.21.30.png?dl=1)
##Code:
```java
//firstly, we create an layout, this determines how our inventory should look like
            ExactLayout layout = new ExactLayout("rrrgggrrr",
                                                 "bbbgdgbbb", //you may recognize this code style from recipe initialization
                                                 "rrrgggrrr");//every character represents one slot in your inventory
                                                                     //the inventory size is automatically determined by the amount of characters
            //now we have to link every char with the wanted item:
            layout.set('r', new GUILabel("red", Material.STAINED_GLASS_PANE,(byte) 14)); //the GUILabel is just a norma, unmovable item with
            layout.set('g', new GUILabel("gold", Material.GOLD_BLOCK));                    // a custom name (e.g. in Swift JLabel.class)
            layout.set('b', new GUILabel("black", Material.STAINED_GLASS_PANE,(byte) 15));//<- sub id of block STAINED_GLASS_PANE (e.g. black)
            layout.set('d', new GUILabel("diamond", Material.DIAMOND_BLOCK));

            //The McGui class represents a openable inventory with title "First Steps" and our previously created layout
            McGui gui = new McGui(Test.plugin,"First Steps", layout);
            gui.draw(player); //this makes the player open the inventory
```

##Result:
Now we have an inventory that basically does.. nothing.. Nice!<br>
By default all elements (items) are locked, so you cant move, click or shift them out of the inventory.<br>
Remember: the inventory contents are **not** recomputed by calling `.draw()` because of performance reasons.

##Articles you might be interested in:
+ [ExactLayout]()
+ [GUILabel]()
+ [McGui]()