```
      <br/>
        <table cellspacing="0" cellpadding="8" border="0" align="right" bgcolor="#dddddd">
          <tr><td>
          Browse documentation <a href="http://www.coin-or.org/metslib/docs/stable/0.5/html/">online</a>
          </td></tr>
          <tr><td>
            Quick download:<br/>
            <a href="http://www.coin-or.org/download/source/metslib/metslib-0.5.3.tgz">0.5.3 release</a><br/>
            <a href="http://www.coin-or.org/download/source/metslib/Examples-0.5.3.tgz">0.5.3 examples</a><br/>
            <a href="http://www.coin-or.org/metslib/docs/stable/0.5/metslib-tr.pdf">0.5.3 PDF/TR</a>
          </td></tr>
          <tr><td>
          Don't forget to join and contribute<br/> your questions on the <a href="http://list.coin-or.org/mailman/listinfo/metslib">MAILING LIST</a>
          </td></tr>
          <tr><td>
          NEWS: METSlib 0.5.3 (2011-05-05):
          <ul>
          <li>New <a href="http://www.coin-or.org/metslib/docs/stable/0.5/metslib-tr.pdf">PDF</a> document describes the library. (updated 2011-06-29)
          <li>Converted to header only format (the library contains only .h files).
          <li>Fixed lots of bugs. 
          </ul>
          </td></tr>

        </table>
      </form>
```

![](http://www.coin-or.org/metslib/metslib-h.png)


# Welcome to the METSlib tabu search framework home page

_Note that these project webpages are based on Wiki, which allows web users to modify the content to correct typos, add information, or share their experience and tips with other users.  You are welcome to contribute to these project webpages.  To edit these pages or submit a ticket you must first [register and login](http://www.coin-or.org/usingTrac.html)._

= Introduction = 

METSlib is a metaheuristic modeling framework and optimization toolkit in modern C++ released as !Free/Libre/Open Source Software.

Model and algorithms are modular: *any search algorithm* can be applied to the *same model*. On the other hand *no assumption is made on the model*, you can work on any problem type: timetabling, assignment problems, vehicle routing, bin-packing and so on.

Once you have implemented your model in the problem framework, the library makes easy testing different Tabu Search strategies or even different algorithms (Simulated Annealing or other local search based algorithms) with a few lines of code.

METSlib hides the nuts and bolts of the algorithms from your code, you are only supposed to code the problem logic, not the search algorithm, this results in clearer code, which is also easier to read: your search strategy can be better understood and modified with less effort.
 
The toolkit implements the basics of some metaheuristic algorithms:

 * Simple local search
 * Simulated Annealing (with linear, exponential and custom cooling schedule)
 * Last but not least, *Tabu Search*.

It's really easy to code other metaheuristics based on the previous ones:
 * Random Restart Local Search
 * Variable Neighborhood Search
 * Iterated Local Search

METSlib was tested with GCC 4.3.x and 4.4.x, but written with portability in mind, so, even if no build file for specific IDEs are provided, it should be simple to add one: the only requirement is a fairly recent C++ compiler with support for the TR1 extension. The correct way to build the library is to use the provided configure script (the script needs a Unix system or, on Windows, the [CygWin](http://www.cygwin.com) compatibility layer). 

To use any algorithm you must implement an objective function, a neighborhood exploration strategy (move manager) and the actual moves.

If you choose Tabu Search metaheuristic you are free to use some of the already implemented termination criteria, tabu lists, and aspiration criteria, or you can implement you own specialized versions.

If you opt for Simulated Annealing you can use one of the provided cooling schedules or implement your own.

This OO library was inspired by the [OTS](http://www.coin-or.org/Ots) library released by the Coin-OR project. It was started by me in 2006 during the period of my master thesis with invaluable support from people of the [Global Optimization Laboratory](http://gol.dsi.unifi.it/), and refined in the following years.

METSlib is [Open Source](http://www.opensource.org/) and is covered by the [GNU GPL v3](http://www.gnu.org/licenses/gpl.txt) license or, at you option, by the [EPL-1.0](https://opensource.org/licenses/EPL-1.0). Other licenses can be considered by the author if needed. Feel free to join the [mailing list](http://list.coin-or.org/mailman/listinfo/metslib), add tickets (you need to [register](https://projects.coin-or.org/metslib/register) first), send hints, and contribution.


# Users

 * *Are you using METSlib in your project?* I'll be pleased to know what you are using METSlib for and to have your feedback. Write me at <mirko (dot) maischberger (at) gmail (dot) com>.
 * Have you spotted a typo or a poor english sentence? Please report it to me or correct it yourself in pure wiki spirit.
 * Would you like to suggest a missing feature? Join the mailing list, discuss the feature and, possibly, provide code ;).



# Getting METSlib releases


## 0.5.3 (2011-05-05)

Version 0.5.3 is a public release of METSlib on COIN-OR. 
 * [download METSlib sources](http://www.coin-or.org/download/source/metslib/metslib-0.5.3.tgz)
 * [download Examples](http://www.coin-or.org/download/source/metslib/Examples-0.5.3.tgz)
 * [New (alpha) document describing METSlib usage](http://www.coin-or.org/metslib/docs/stable/0.5/metslib-tr.pdf) (please send me your comments on this document)
 * [download documentation (doxygen)](http://www.coin-or.org/download/source/metslib/metslib-doxydoc-0.5.3.tgz)
 * [Read API documentation online](http://www.coin-or.org/metslib/docs/stable/0.5/html)

 * Please join the [mailing list](http://list.coin-or.org/mailman/listinfo/metslib) for support requests and bug reporting.


## Older releases

 * [Release repository](http://www.coin-or.org/download/source/metslib/) of older, buggy and possibly useless versions of the library.
 * [Migration Guide from 0.4.x to 0.5.x](./MigrationGuide)

-  Mirko Maischberger <[mailto:mirko.maischberger`@`gmail.com]> ([register](https://projects.coin-or.org/metslib/register) and login to view)


