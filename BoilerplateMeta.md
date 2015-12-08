<!-- Name: BoilerplateMeta -->
<!-- Version: 1 -->
<!-- Last-Modified: 2010/01/25 20:59:10 -->
<!-- Author: palvaro -->
# Send this program to the past

For the time being, there's an issue with c4 in that if you install a new program, it does not see deltas that occurred before it was installed.  Hence you need to "kick it."  

The metacatalogs never produce any deltas.  They are populated before any programs are installed; like Everest, they are just there.  A hack is to make sure all programs that reference metatables have a driver in the derivation to produce the deltas: in this case, p(), which will need to occur in all derivations.



    /* boilerplate:
      needed to make the rule fire, because the metatables
      are populated "before" the program.
    */
    define(p, keys(0), {int8});
    p(1);

