<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "https://www.w3.org/TR/html4/strict.dtd">
<html lang="en">
  <head>
    <meta http-equiv=Content-Type content="text/html; charset=UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
  </head>
  <body>
    <div class="bodycontainer">
      <table width=100% cellpadding=0 cellspacing=0 border=0>
        <tr height=14px>
          <td width=143>
            <img src="https://www.gmail.com/mail/help/images/logonew.gif" width=143 height=59 alt="Gmail" class="logo">
          </td>
          <td align=right>
            <font size=-1 color=#777>
              <b>
                Chris Cox &lt;cox.crc@gmail.com&gt;
              </b>
            </font>
          </td>
        </tr>
      </table>
      <hr>
      <div class="maincontent">
        <table width=100% cellpadding=0 cellspacing=0 border=0>
          <tr>
            <td>
              <font size=+1>
                <b>
                  changing the aae corpus
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                2 messages
              </font>
            </td>
          </tr>
        </table>
        <hr>
        <table width=100% cellpadding=0 cellspacing=0 border=0 class="message">
          <tr>
            <td>
              <font size=-1>
                <b>
                  Mark Seidenberg
                </b>
                &lt;msseidenberg@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, Jul 10, 2015 at 8:47 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen MacDonald &lt;mcmacdonald@me.com&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                hi. this is the time to tweak the procedures by which the “AAE” training corpora are derived.
                                <br />
                                <br />
                                currently, you Chris have changed the features listed in the slide below, and when more than one of the changes applied to a given word, you applied one of them (as I understand it).
                                <br />
                                <br />
                                2 and 3 seem OK;&nbsp; 1 is overaggressive.&nbsp; it occurs in some words but not very often. so applying it everyplace creates weirdness.
                                <br />
                                <br />
                                I’m attaching a section from a description of AAE phonology from Craig et al. (and also the paper, FYI).&nbsp; the features are not listed by how frequently they occur.&nbsp; they got on the list if they occur at least some of the time, but that may be relatively infrequently.
                                <br />
                                <br />
                                so: we are safe in continuing to use 2 and 3.
                                <br />
                                <br />
                                one possibility is to just delete the (1) changes.
                                <br />
                                <br />
                                but do we need/want to change words in other ways?&nbsp; the main consideration is that we be able to create AAE corpora for which a sufficient number of words have different pronunciations.&nbsp; and we want to continue using two versions, with “high” vs. “low” proportions of AAE pronunciations.
                                <br />
                                <br />
                                the other consideration is that it might be nice to have a version of aAE that has more than just these two features—but I’m not sure this is so important.
                                <br />
                                <br />
                                If enough items are affected by applying 2 and 3, maybe we just do that.&nbsp; Just create high and low proportion AAE corpora using these features.&nbsp; But, if this doesn’t affect enough of the samples of 500 words you are using, then another feature or two will have to be included, correct?
                                <br />
                                <br />
                                The master corpus of words you are drawing the 500 word samples from is limited to monosyllabic ones, right?&nbsp; &nbsp;In which case, most of the listed properties are inapplicable, like dropping syllables and such.
                                <br />
                                <br />
                                You could include the changes that apply to relatively small subsets of words, like (3) and (9).
                                <br />
                                <br />
                                about (3), the question is how many words in the master list would be affected by this.&nbsp; seems like it would be easy to implement.
                                <br />
                                <br />
                                about (9), Maryellen, do you understand what words this would apply to?&nbsp; maybe we could just say, apply this to certain diphthongs rather than all of them.&nbsp; or should we ignore it entirely?&nbsp; it could be another example like the current devoicing thing, where the feature does occur but applying it everywhere it could occur would be weird.
                                <br />
                                <br />
                                <br />
                                intermediate recommendation:&nbsp; Chris, determine what proportions of items are affected if you only include 2 and 3.&nbsp; get rid of the devoicing.&nbsp; we need to know if there would be enough words to continue creating high vs. low proportion corpora.
                                <br />
                                <br />
                                If so, we only have to decide whether to go with just these two features or add in another one for variety.
                                <br />
                                <br />
                                If not, we have to add in another feature or two.
                                <br />
                                <br />
                                that’s how I understand it.
                                <br />
                                <br />
                                MSS
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br/>
                                <br />
                                <br/>
                                <br />
                                <br />
                                Mark S. Seidenberg
                                <br />
                                Vilas Research Professor
                                <br />
                                Donald O. Hebb Professor
                                <br />
                                Department of Psychology
                                <br />
                                University of Wisconsin-Madison
                                <br />
                                <br/>
                                <br />
                                1202 W. Johnson St.
                                <br />
                                Madison WI 53706
                                <br />
                                <a href="http://lcnl.wisc.edu" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523300003000&amp;usg=AFQjCNH_XyTA40kzKKjb_B-UycP8gw2c2g" rel="noreferrer" target="_blank">
                                  http://lcnl.wisc.edu
                                </a>
                                <br />
                                <br />
                                On sabbatical at Stanford University, 2014-2015 academic year
                                <br />
                                <br />
                                <br/>
                              </font>
                            </div>
                            <br clear=all>
                            <div style="width:50%;border-top:2px #AAAAAA solid">
                            </div>
                            <table class=att cellspacing=0 cellpadding=5 border=0>
                              <tr>
                                <td colspan=2>
                                  <b style="padding-left:3">
                                    3 attachments
                                  </b>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14e7bbf4a8e1011d&amp;attid=0.3&amp;disp=attd&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14e7bbf4a8e1011d&amp;attid=0.3&amp;disp=thd&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              PastedGraphic-1.tiff
                                            </b>
                                            <br/>
                                            243K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14e7bbf4a8e1011d&amp;attid=0.1&amp;disp=attd&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://github.com/crcox/aae/files/1131611/500dict_with_aae.txt">aae corpus features.pdf</a>
                                            </b>
                                            <br/>
                                            25K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14e7bbf4a8e1011d&amp;attid=0.5&amp;disp=attd&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              Phonological_features_of_
                                              <wbr />
                                                child_African_American_
                                                <wbr />
                                                  English.pdf
                                            </b>
                                            <br/>
                                            2731K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                            </table>
                      </table>
        </table>
        <hr>
        <table width=100% cellpadding=0 cellspacing=0 border=0 class="message">
          <tr>
            <td>
              <font size=-1>
                <b>
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Jul 15, 2015 at 9:51 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;msseidenberg@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Maryellen MacDonald &lt;mcmacdonald@me.com&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                <div dir="ltr">
                                  Hi Mark and Maryellen,
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In the 3000 word corpus there are:
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <div>
                                      <font face="monospace, monospace">
                                          consonant_cluster_reduction: 444
                                      </font>
                                    </div>
                                    <div>
                                      <font face="monospace, monospace">
                                          postvocalic_reduction:       139
                                      </font>
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    So about a fifth of the words are affected. The devoicing rule would have affected an additional 329.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    For completeness, the affected words are listed below. If you actually wanted to do anything with these words, I could format them more conveniently. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Chris
                                  </div>
                                  <div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      &#39;consonant_cluster_reduction&#39;: [&#39;knelt&#39;, &#39;lord&#39;, &#39;pact&#39;, &#39;vast&#39;, &#39;wept&#39;, &#39;force&#39;, &#39;pulse&#39;, &#39;christ&#39;, &#39;told&#39;, &#39;nicks&#39;, &#39;herd&#39;, &#39;cart&#39;, &#39;cult&#39;, &#39;glance&#39;, &#39;wart&#39;, &#39;hurt&#39;, &#39;hold&#39;, &#39;must&#39;, &#39;soils&#39;, &#39;wand&#39;, &#39;want&#39;, &#39;times&#39;, &#39;end&#39;, &#39;farce&#39;, &#39;bunt&#39;, &#39;lax&#39;, &#39;shirt&#39;, &#39;third&#39;, &#39;worst&#39;, &#39;fix&#39;, &#39;thrust&#39;, &#39;band&#39;, &#39;roast&#39;, &#39;went&#39;, &#39;bond&#39;, &#39;ward&#39;, &#39;smart&#39;, &#39;hand&#39;, &#39;slept&#39;, &#39;dwelt&#39;, &#39;hearse&#39;, &#39;guild&#39;, &#39;guilt&#39;, &#39;mind&#39;, &#39;taint&#39;, &#39;mint&#39;, &#39;chest&#39;, &#39;cleft&#39;, &#39;zounds&#39;, &#39;foist&#39;, &#39;aunt&#39;, &#39;toast&#39;, &#39;quaint&#39;, &#39;bust&#39;, &#39;waltz&#39;, &#39;coast&#39;, &#39;wrest&#39;, &#39;weird&#39;, &#39;best&#39;, &#39;terms&#39;, &#39;rolled&#39;, &#39;spurt&#39;, &#39;cox&#39;, &#39;runt&#39;, &#39;hers&#39;, &#39;tint&#39;, &#39;dots&#39;, &#39;loft&#39;, &#39;drugs&#39;, &#39;joust&#39;, &#39;lift&#39;, &#39;hoist&#39;, &#39;child&#39;, &#39;east&#39;, &#39;cant&#39;, &#39;jest&#39;, &#39;stint&#39;, &#39;wound&#39;, &#39;nix&#39;, &#39;kept&#39;, &#39;left&#39;, &#39;just&#39;, &#39;board&#39;, &#39;dreamt&#39;, &#39;burnt&#39;, &#39;gift&#39;, &#39;hunt&#39;, &#39;sparse&#39;, &#39;dense&#39;, &#39;fox&#39;, &#39;cord&#39;, &#39;bold&#39;, &#39;bolt&#39;, &#39;bound&#39;, &#39;ford&#39;, &#39;fort&#39;, &#39;pest&#39;, &#39;gland&#39;, &#39;mold&#39;, &#39;graft&#39;, &#39;smelt&#39;, &#39;test&#39;, &#39;felt&#39;, &#39;dance&#39;, &#39;mild&#39;, &#39;midst&#39;, &#39;pierce&#39;, &#39;vex&#39;, &#39;yeast&#39;, &#39;word&#39;, &#39;blast&#39;, &#39;svelte&#39;, &#39;round&#39;, &#39;trend&#39;, &#39;cost&#39;, &#39;port&#39;, &#39;curse&#39;, &#39;melt&#39;, &#39;boost&#39;, &#39;meld&#39;, &#39;hoarse&#39;, &#39;box&#39;, &#39;boast&#39;, &#39;shift&#39;, &#39;cyst&#39;, &#39;post&#39;, &#39;pert&#39;, &#39;heart&#39;, &#39;heard&#39;, &#39;pond&#39;, &#39;tilt&#39;, &#39;pint&#39;, &#39;max&#39;, &#39;crept&#39;, &#39;stilt&#39;, &#39;shield&#39;, &#39;colt&#39;, &#39;cold&#39;, &#39;halt&#39;, &#39;flint&#39;, &#39;wont&#39;, &#39;gird&#39;, &#39;sox&#39;, &#39;thirst&#39;, &#39;quart&#39;, &#39;card&#39;, &#39;grist&#39;, &#39;punt&#39;, &#39;first&#39;, &#39;blind&#39;, &#39;rind&#39;, &#39;draft&#39;, &#39;daunt&#39;, &#39;friend&#39;, &#39;wax&#39;, &#39;grunt&#39;, &#39;and&#39;, &#39;rend&#39;, &#39;ant&#39;, &#39;sax&#39;, &#39;rent&#39;, &#39;haste&#39;, &#39;blunt&#39;, &#39;sect&#39;, &#39;frost&#39;, &#39;tract&#39;, &#39;angst&#39;, &#39;squint&#39;, &#39;axe&#39;, &#39;salt&#39;, &#39;mince&#39;, &#39;scarce&#39;, &#39;tend&#39;, &#39;ground&#39;, &#39;gourd&#39;, &#39;jolt&#39;, &#39;germs&#39;, &#39;nonce&#39;, &#39;yield&#39;, &#39;priest&#39;, &#39;pants&#39;, &#39;burst&#39;, &#39;sport&#39;, &#39;teens&#39;, &#39;oust&#39;, &#39;terse&#39;, &#39;jeans&#39;, &#39;west&#39;, &#39;gist&#39;, &#39;shaft&#39;, &#39;mount&#39;, &#39;cast&#39;, &#39;vest&#39;, &#39;purse&#39;, &#39;deft&#39;, &#39;roost&#39;, &#39;kilt&#39;, &#39;manse&#39;, &#39;hint&#39;, &#39;verse&#39;, &#39;hind&#39;, &#39;tart&#39;, &#39;squirt&#39;, &#39;zest&#39;, &#39;whence&#39;, &#39;stand&#39;, &#39;hex&#39;, &#39;start&#39;, &#39;flirt&#39;, &#39;rust&#39;, &#39;taste&#39;, &#39;hound&#39;, &#39;drift&#39;, &#39;mast&#39;, &#39;caste&#39;, &#39;glimpse&#39;, &#39;crest&#39;, &#39;sound&#39;, &#39;worse&#39;, &#39;tent&#39;, &#39;list&#39;, &#39;sand&#39;, &#39;fence&#39;, &#39;past&#39;, &#39;crust&#39;, &#39;nurse&#39;, &#39;wild&#39;, &#39;thrift&#39;, &#39;faint&#39;, &#39;wield&#39;, &#39;raft&#39;, &#39;flax&#39;, &#39;malt&#39;, &#39;prompt&#39;, &#39;shard&#39;, &#39;pons&#39;, &#39;sense&#39;, &#39;needs&#39;, &#39;court&#39;, &#39;mould&#39;, &#39;plant&#39;, &#39;alps&#39;, &#39;short&#39;, &#39;coax&#39;, &#39;pant&#39;, &#39;held&#39;, &#39;its&#39;, &#39;rant&#39;, &#39;blest&#39;, &#39;found&#39;, &#39;hard&#39;, &#39;fist&#39;, &#39;hart&#39;, &#39;since&#39;, &#39;hilt&#39;, &#39;print&#39;, &#39;quince&#39;, &#39;nest&#39;, &#39;dirt&#39;, &#39;guest&#39;, &#39;dust&#39;, &#39;dint&#39;, &#39;bland&#39;, &#39;mist&#39;, &#39;horse&#39;, &#39;script&#39;, &#39;least&#39;, &#39;paint&#39;, &#39;saint&#39;, &#39;part&#39;, &#39;weld&#39;, &#39;kind&#39;, &#39;fold&#39;, &#39;blond&#39;, &#39;built&#39;, &#39;trance&#39;, &#39;moist&#39;, &#39;build&#39;, &#39;chart&#39;, &#39;tryst&#39;, &#39;most&#39;, &#39;gilt&#39;, &#39;blend&#39;, &#39;gold&#39;, &#39;fond&#39;, &#39;font&#39;, &#39;find&#39;, &#39;fiend&#39;, &#39;breast&#39;, &#39;theft&#39;, &#39;art&#39;, &#39;bard&#39;, &#39;sold&#39;, &#39;bronze&#39;, &#39;last&#39;, &#39;gaunt&#39;, &#39;vault&#39;, &#39;belt&#39;, &#39;coarse&#39;, &#39;fund&#39;, &#39;pound&#39;, &#39;suds&#39;, &#39;grant&#39;, &#39;grand&#39;, &#39;leapt&#39;, &#39;spent&#39;, &#39;grind&#39;, &#39;spend&#39;, &#39;chord&#39;, &#39;stunt&#39;, &#39;prince&#39;, &#39;source&#39;, &#39;quest&#39;, &#39;flux&#39;, &#39;bounce&#39;, &#39;scald&#39;, &#39;pelt&#39;, &#39;lard&#39;, &#39;snort&#39;, &#39;ounce&#39;, &#39;fast&#39;, &#39;clots&#39;, &#39;lint&#39;, &#39;curt&#39;, &#39;strand&#39;, &#39;haunt&#39;, &#39;curd&#39;, &#39;crypt&#39;, &#39;lend&#39;, &#39;lens&#39;, &#39;lent&#39;, &#39;land&#39;, &#39;rinse&#39;, &#39;once&#39;, &#39;send&#39;, &#39;sent&#39;, &#39;meant&#39;, &#39;dealt&#39;, &#39;blitz&#39;, &#39;bird&#39;, &#39;stance&#39;, &#39;chant&#39;, &#39;sword&#39;, &#39;makes&#39;, &#39;duct&#39;, &#39;apt&#39;, &#39;volt&#39;, &#39;next&#39;, &#39;sort&#39;, &#39;tax&#39;, &#39;mend&#39;, &#39;lapse&#39;, &#39;point&#39;, &#39;bent&#39;, &#39;rapt&#39;, &#39;bend&#39;, &#39;skirt&#39;, &#39;mix&#39;, &#39;six&#39;, &#39;aft&#39;, &#39;act&#39;, &#39;tact&#39;, &#39;wrist&#39;, &#39;bind&#39;, &#39;mart&#39;, &#39;thence&#39;, &#39;feast&#39;, &#39;thwart&#39;, &#39;tempt&#39;, &#39;yard&#39;, &#39;hence&#39;, &#39;scent&#39;, &#39;strict&#39;, &#39;laps&#39;, &#39;scant&#39;, &#39;beard&#39;, &#39;feint&#39;, &#39;sex&#39;, &#39;waist&#39;, &#39;false&#39;, &#39;lilt&#39;, &#39;brand&#39;, &#39;dent&#39;, &#39;fact&#39;, &#39;qualms&#39;, &#39;text&#39;, &#39;taps&#39;, &#39;hops&#39;, &#39;joint&#39;, &#39;course&#39;, &#39;gust&#39;, &#39;fixed&#39;, &#39;brunt&#39;, &#39;swift&#39;, &#39;vent&#39;, &#39;ships&#39;, &#39;cent&#39;, &#39;waste&#39;, &#39;tense&#39;, &#39;wilt&#39;, &#39;fault&#39;, &#39;flex&#39;, &#39;lust&#39;, &#39;veldt&#39;, &#39;bald&#39;, &#39;beast&#39;, &#39;fierce&#39;, &#39;rift&#39;, &#39;welt&#39;, &#39;oops&#39;, &#39;oft&#39;, &#39;lest&#39;, &#39;front&#39;, &#39;rest&#39;, &#39;dost&#39;, &#39;taunt&#39;, &#39;crux&#39;, &#39;lost&#39;, &#39;soft&#39;, &#39;trust&#39;, &#39;corpse&#39;, &#39;slant&#39;, &#39;host&#39;, &#39;paste&#39;, &#39;swept&#39;, &#39;world&#39;, &#39;chance&#39;, &#39;seeds&#39;, &#39;guard&#39;, &#39;jinx&#39;, &#39;count&#39;, &#39;twist&#39;, &#39;glint&#39;, &#39;old&#39;, &#39;lance&#39;, &#39;quartz&#39;, &#39;draught&#39;, &#39;wind&#39;, &#39;else&#39;, &#39;ghost&#39;, &#39;sphinx&#39;, &#39;shunt&#39;, &#39;bakes&#39;, &#39;craft&#39;], 
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      &#39;postvocalic_reduction&#39;: [&#39;four&#39;, &#39;lore&#39;, &#39;lure&#39;, &#39;blur&#39;, &#39;sneer&#39;, &#39;ore&#39;, &#39;err&#39;, &#39;fir&#39;, &#39;shear&#39;, &#39;choir&#39;, &#39;dour&#39;, &#39;roar&#39;, &#39;queer&#39;, &#39;bar&#39;, &#39;fair&#39;, &#39;score&#39;, &#39;ire&#39;, &#39;here&#39;, &#39;beer&#39;, &#39;air&#39;, &#39;near&#39;, &#39;sure&#39;, &#39;dear&#39;, &#39;bore&#39;, &#39;for&#39;, &#39;core&#39;, &#39;burr&#39;, &#39;peer&#39;, &#39;war&#39;, &#39;fore&#39;, &#39;hear&#39;, &#39;dare&#39;, &#39;floor&#39;, &#39;chair&#39;, &#39;ware&#39;, &#39;pore&#39;, &#39;spire&#39;, &#39;stair&#39;, &#39;car&#39;, &#39;sour&#39;, &#39;swore&#39;, &#39;mar&#39;, &#39;tore&#39;, &#39;nor&#39;, &#39;square&#39;, &#39;care&#39;, &#39;flare&#39;, &#39;sheer&#39;, &#39;were&#39;, &#39;tsar&#39;, &#39;wire&#39;, &#39;pair&#39;, &#39;where&#39;, &#39;sear&#39;, &#39;spare&#39;, &#39;tour&#39;, &#39;boar&#39;, &#39;mare&#39;, &#39;barre&#39;, &#39;par&#39;, &#39;snare&#39;, &#39;squire&#39;, &#39;smear&#39;, &#39;jeer&#39;, &#39;your&#39;, &#39;her&#39;, &#39;there&#39;, &#39;gore&#39;, &#39;hire&#39;, &#39;deer&#39;, &#39;poor&#39;, &#39;corps&#39;, &#39;far&#39;, &#39;scour&#39;, &#39;more&#39;, &#39;door&#39;, &#39;hour&#39;, &#39;share&#39;, &#39;sphere&#39;, &#39;scar&#39;, &#39;stir&#39;, &#39;shore&#39;, &#39;tear&#39;, &#39;hare&#39;, &#39;dire&#39;, &#39;store&#39;, &#39;pare&#39;, &#39;clear&#39;, &#39;rear&#39;, &#39;fire&#39;, &#39;fur&#39;, &#39;cheer&#39;, &#39;chore&#39;, &#39;cur&#39;, &#39;per&#39;, &#39;wore&#39;, &#39;char&#39;, &#39;cure&#39;, &#39;sore&#39;, &#39;pyre&#39;, &#39;tar&#39;, &#39;heir&#39;, &#39;pour&#39;, &#39;swear&#39;, &#39;fare&#39;, &#39;sir&#39;, &#39;pure&#39;, &#39;whir&#39;, &#39;flair&#39;, &#39;our&#39;, &#39;czar&#39;, &#39;stare&#39;, &#39;yore&#39;, &#39;scare&#39;, &#39;their&#39;, &#39;gear&#39;, &#39;bare&#39;, &#39;are&#39;, &#39;fear&#39;, &#39;tire&#39;, &#39;jar&#39;, &#39;bear&#39;, &#39;spur&#39;, &#39;wear&#39;, &#39;veer&#39;, &#39;whore&#39;, &#39;steer&#39;, &#39;flour&#39;, &#39;spear&#39;, &#39;pier&#39;, &#39;glare&#39;, &#39;hair&#39;, &#39;lear&#39;, &#39;pear&#39;, &#39;rare&#39;, &#39;mere&#39;, &#39;ear&#39;, &#39;year&#39;, &#39;star&#39;]
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                </div>
                                <div class="gmail_extra">
                                  <br>
                                  <div class="gmail_quote">
                                    <div style='padding:5 0'>
                                      <font size=1 color=#888888>
                                        [Quoted text hidden]
                                      </font>
                                    </div>
                                    <blockquote class="gmail_quote" style="margin:0 0 0 .8ex;border-left:1px #ccc solid;padding-left:1ex">
                                      <div style='padding:5 0'>
                                        <font size=1 color=#888888>
                                          [Quoted text hidden]
                                        </font>
                                      </div>
                                      Mark S. Seidenberg
                                      <br>
                                      Vilas Research Professor
                                      <br>
                                      Donald O. Hebb Professor
                                      <br>
                                      Department of Psychology
                                      <br>
                                      University of Wisconsin-Madison
                                      <br>
                                      <br>
                                      <br>
                                      1202 W. Johnson St.
                                      <br>
                                      Madison WI 53706
                                      <br>
                                      <a href="http://lcnl.wisc.edu" rel="noreferrer" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523299998000&amp;usg=AFQjCNGZneL0NGAAzZ89mAAfRmVSO-M3Fg">
                                        http://lcnl.wisc.edu
                                      </a>
                                      <br>
                                      <br>
                                      On sabbatical at Stanford University, 2014-2015 academic year
                                      <br>
                                      <br>
                                      <br>
                                    </blockquote>
                                  </div>
                                  <br>
                                </div>
                              </font>
                            </div>
                      </table>
        </table>
      </div>
    </div>
  </body>
</html>
