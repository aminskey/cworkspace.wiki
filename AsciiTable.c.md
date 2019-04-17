# Ascii Table

## How it Works

The program opens another screen, and it prints the Ascii Characters, if you press F10 or fn F10
then the program shows the extended ascii characters.

### What is Happening: Overview
L7. I initiate stdscr using initscr();
      
      initscr();

L12. Creating A Window called ea and giving location and length, width parameters

      WINDOW *ea=newwin(y-y/2,x/2,0,85);

L15. Starting Colors

      start_color();

L16 - 17. Initiating colors and giving ID

      init_pair(1,COLOR_WHITE,COLOR_RED);
      init_pair(2,COLOR_WHITE,COLOR_BLUE);

L20. Initiating Keypad for window ea

      keypad(ea,true);

L27 - 41. Making Ascii table

L42. Refreshing main screen

      refresh();

L43. Assigning c to input

      c=wgetch(ea);
L44. If input is F10

      if(c==KEY_F(10))

L45 - 79. Print Extended Ascii Table

L81. Outlining the ea window

      box(ea,0,0);

L84. Printing Extended Ascii Characters to the standard screen

      mvwprintw(ea,1,1,"EXTENDED ASCII-TABLE");

L87. Refreshing Window ea

L88 - 89. Else statement

    }else{
      c=wgetch
    }
L91. Get Input
     getch();
L92. Ending stdscr

     endwin();
