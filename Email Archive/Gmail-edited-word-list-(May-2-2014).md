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
                  edited word list
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                9 messages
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
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 2, 2014 at 4:22 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                <br />
                                Anguished note added after writing message:
                                <br />
                                I created a file with words to be deleted in BOLD but neglected to save it with this formatting.&nbsp; Now I have to do it over again.&nbsp; It will take a half hour or so.
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                <br />
                                now is the time to clean up the training corpora, for sure.
                                <br />
                                <br />
                                the 3K list you were using was derived from the original SM89 model.&nbsp; That list included all monosyllabic words in the Kucera and Francis corpus, which dates from the 1960s.&nbsp; (In case it is helpful, I am attaching a longer list of monosyllabic words.&nbsp; &nbsp;it includes a lot more plurals and words that were missing from KF.)
                                <br />
                                <br />
                                the 3K list has a lot of oddities.
                                <br />
                                <br />
                                it is missing many common words, and it includes words that are either obscure (because they fell out of use) or highly unusual or even misspelled.
                                <br />
                                <br />
                                It includes both singular and plural forms of some words but not others.&nbsp; It includes verbs like MAKE and MAKES but the inflected form is included for only some verbs.
                                <br />
                                <br />
                                there are words like JEANS which almost never appear in the singular.
                                <br />
                                <br />
                                it includes words like NICHE that people pronounce two different ways (Neesh and Nitch).
                                <br />
                                <br />
                                it includes a few homographs like WIND, which were given one pronunciation.&nbsp; with semantics in the model, it could be trained on both pronunciations (which are associated with different meanings).
                                <br />
                                <br />
                                <br />
                                so, what to do to keep it simple but not be unattentive to these idiosyncracies?
                                <br />
                                <br />
                                In the attached list I put in bold words to delete.
                                <br />
                                <br />
                                I put a few in italics.&nbsp; they illustrate questionable ones, but I did not mark all of them.&nbsp; whether to include them depends on what we decide about issues mentioned above.&nbsp; include plurals or not?&nbsp; include verbs like MAKES or not?
                                <br />
                                <br />
                                the noun plurals and inflected verbs like MAKES (there are some past tenses too) interact with morphological differences between AAE and SAE.&nbsp; the inflections tend to get dropped because of the morphology&nbsp; (&quot;He make a million dollars&quot;,&nbsp; &quot;Them boy [plural] in trouble.&quot;)&nbsp; &nbsp;I'm not sure if these two constraints always coincide or not.
                                <br />
                                <br />
                                Maryellen, do you have any suggestion here?&nbsp; should we just allow these inflections in the set and see what happens?
                                <br />
                                <br />
                                <br />
                                <br />
                                my recommendation:&nbsp; get rid of the obscure/foreign words and the ones for which people don't agree on the pronunciation like NICHE.&nbsp; also a few offensive words that can be safely excluded.
                                <br />
                                decide whether to train the homographs like WIND with two meanings and two pronunciations.
                                <br />
                                <br />
                                the rest: it doesn't much matter as long as we do something consistent.
                                <br />
                                <br />
                                <br />
                                MSS
                                <br />
                                <br />
                              </font>
                            </div>
                            <br clear=all>
                            <div style="width:50%;border-top:2px #AAAAAA solid">
                            </div>
                            <table class=att cellspacing=0 cellpadding=5 border=0>
                              <tr>
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=145bd87f692f47dd&amp;attid=0.0.1&amp;disp=inline&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/txt.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          <a href="https://github.com/crcox/aae/files/1131609/long.monosyllabic.wordlist.txt">long monosyllabic wordlist.txt</a>
                                        </b>
                                        <br/>
                                        52K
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
                Fri, May 2, 2014 at 4:26 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Lang Chen &lt;halleycl@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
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
                                  Ah! That&#39;s terrible. Thanks a lot for doing this, Mark.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I&#39;ll take your formatted file, once re-done, and integrate it into the pipeline with documentation. We should be golden after that.
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      Chris
                                    </div>
                                  </font>
                                </div>
                                <div style='padding:5 0'>
                                  <font size=1 color=#888888>
                                    [Quoted text hidden]
                                  </font>
                                </div>
                              </font>
                            </div>
                      </table>
        </table>
        <hr>
        <table width=100% cellpadding=0 cellspacing=0 border=0 class="message">
          <tr>
            <td>
              <font size=-1>
                <b>
                  Mark Seidenberg
                </b>
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 2, 2014 at 5:39 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Lang Chen &lt;halleycl@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                <div style="word-wrap:break-word">
                                  here&#39;s a commented, corrected list.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    be careful because the final letter got left off in a few words when I created the list.  (don&#39;t use this as the actual list of stimuli because of this.)
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    to do for sure;
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    1. delete obscure, misspelled, foreign words.  I marked several.  they&#39;re in bold
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    2. delete a couple of words where the word has two pronunciations like NICHE.  I think I marked a couple of these.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    3. decide what to do about homographs like WIND.  two pronunciations, two meanings. in the original list, only one pronunciation was included.  train on both alternatives now that we have semantics?
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I flagged most of these; I could have missed some.  whatever.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    4. decide what to do about inflected items.  these include verbs like MAKE-MAKES, a few past tenses, and some that have the -s inflection that could be either plural nouns or second person inflected verbs like SEED-SEEDS (could be nouns or verbs)
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    5. decide what to do for items where the inflected form (e.g., plural) is included but the singular is not.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I tried to flag as many of these as possible but will have missed some.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    for the inflected items, my inclination is to just delete all of them.  they aren&#39;t central to the main issue being addressed here.  we will design a different corpus to look at morphological differences, in the future.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    there are few items like JEANS that almost never appear in the singular, which could be kept.  but it doesn&#39;t much matter.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    to replace these items you could add some high frequency obvious words that weren&#39;t in KF.  they can be obtained from the longer list I sent you.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    MSS
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <div>
                                    </div>
                                  </div>
                                </div>
                                <br/>
                                <div style="word-wrap:break-word">
                                  <div>
                                    <div>
                                      <blockquote type="cite">
                                        <div class="gmail_extra">
                                          <div class="gmail_quote">
                                            <blockquote class="gmail_quote" style="margin:0px 0px 0px 0.8ex;border-left-width:1px;border-left-color:rgb(204,204,204);border-left-style:solid;padding-left:1ex">
                                              <br>
                                              <br>
                                              <br>
                                              <br>
                                              <br>
                                              now is the time to clean up the training corpora, for sure.
                                              <br>
                                              <br>
                                              the 3K list you were using was derived from the original SM89 model.  That list included all monosyllabic words in the Kucera and Francis corpus, which dates from the 1960s.  (In case it is helpful, I am attaching a longer list of monosyllabic words.   it includes a lot more plurals and words that were missing from KF.)
                                              <br>
                                              <br>
                                              the 3K list has a lot of oddities.
                                              <br>
                                              <br>
                                              it is missing many common words, and it includes words that are either obscure (because they fell out of use) or highly unusual or even misspelled.
                                              <br>
                                              <br>
                                              It includes both singular and plural forms of some words but not others.  It includes verbs like MAKE and MAKES but the inflected form is included for only some verbs.
                                              <br>
                                              <br>
                                              there are words like JEANS which almost never appear in the singular.
                                              <br>
                                              <br>
                                              it includes words like NICHE that people pronounce two different ways (Neesh and Nitch).
                                              <br>
                                              <br>
                                              it includes a few homographs like WIND, which were given one pronunciation.  with semantics in the model, it could be trained on both pronunciations (which are associated with different meanings).
                                              <br>
                                              <br>
                                              <br>
                                              so, what to do to keep it simple but not be unattentive to these idiosyncracies?
                                              <br>
                                              <br>
                                              In the attached list I put in bold words to delete.
                                              <br>
                                              <br>
                                              I put a few in italics.  they illustrate questionable ones, but I did not mark all of them.  whether to include them depends on what we decide about issues mentioned above.  include plurals or not?  include verbs like MAKES or not?
                                              <br>
                                              <br>
                                              the noun plurals and inflected verbs like MAKES (there are some past tenses too) interact with morphological differences between AAE and SAE.  the inflections tend to get dropped because of the morphology  (&quot;He make a million dollars&quot;,  &quot;Them boy [plural] in trouble.&quot;)   I&#39;m not sure if these two constraints always coincide or not.
                                              <br>
                                              <br>
                                              Maryellen, do you have any suggestion here?  should we just allow these inflections in the set and see what happens?
                                              <br>
                                              <br>
                                              <br>
                                              <br>
                                              my recommendation:  get rid of the obscure/foreign words and the ones for which people don&#39;t agree on the pronunciation like NICHE.  also a few offensive words that can be safely excluded.
                                              <br>
                                              decide whether to train the homographs like WIND with two meanings and two pronunciations.
                                              <br>
                                              <br>
                                              the rest: it doesn&#39;t much matter as long as we do something consistent.
                                              <br>
                                              <br>
                                              <br>
                                              MSS
                                              <br>
                                              <br>
                                            </blockquote>
                                          </div>
                                          <br>
                                        </div>
                                      </blockquote>
                                    </div>
                                    <br>
                                    <div>
                                      <div style="color:rgb(0,0,0);font-family:Helvetica;font-size:medium;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:-webkit-auto;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                        Mark S. Seidenberg
                                        <br>
                                        Hilldale Professor
                                        <br>
                                        Donald O. Hebb Professor
                                        <br>
                                        Department of Psychology
                                        <br>
                                        University of Wisconsin-Madison
                                        <br>
                                        <br>
                                        1202 W. Johnson St.
                                        <br>
                                        Madison WI 53706
                                        <br>
                                        <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499517957339000&amp;usg=AFQjCNFqHJ_7VelXUMW6qAu36vuOVyXlSw">
                                          http://lcnl.wisc.edu
                                        </a>
                                        <br>
                                      </div>
                                    </div>
                                    <br>
                                  </div>
                                </div>
                                <br/>
                              </font>
                            </div>
                            <br clear=all>
                            <div style="width:50%;border-top:2px #AAAAAA solid">
                            </div>
                            <table class=att cellspacing=0 cellpadding=5 border=0>
                              <tr>
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=145bdce2e64e1119&amp;attid=0.0.1.1&amp;disp=attd&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/doc.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          <a href="https://github.com/crcox/aae/files/1131610/replacement.docx">replacement.docx</a>
                                        </b>
                                        <br/>
                                        52K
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 2, 2014 at 5:59 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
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
                                  Thanks, Mark. I have some thoughts or maybe questions about the undecided issues.
                                  <div>
                                    1. homographs: we can definitely assign two totally different sets of sem representations to the same word. But in the current Sem-Phon model, they will be just like other homophones (in the long run, when we have ortho in the model, situation will be different). Also, the frequency associated with each word should be the raw counts of each printed word out of like 1 million words (I guess) regardless of the meanings. Therefore, the frequency number for homographs like WIND will be the combined ortho frequency for both meanings. Is this correct? If so, during the training, should we just simply divide the current frequency number by the number of meanings the homographs have? Obviously, it is not accurate, and I am not sure how trivial or important this frequency issue is.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    2. Inflected words: I am inclined to excluded those words as well, but we need to estimate its effect on the number of words with AAE pronunciations. Clearly, MAKES and SEEDS will be applied with the cluster reduction rule. Need to see how many of words we still have after excluding them. I do think this decision matters.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Lang
                                  </div>
                                </div>
                                <div class="gmail_extra">
                                  <br>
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
                                      <div style="word-wrap:break-word">
                                        <div>
                                          <div>
                                            <blockquote type="cite">
                                              <div class="gmail_extra">
                                                <div class="gmail_quote">
                                                  <blockquote class="gmail_quote" style="margin:0px 0px 0px 0.8ex;border-left-width:1px;border-left-color:rgb(204,204,204);border-left-style:solid;padding-left:1ex">
                                                    <br>
                                                    <br>
                                                    <br>
                                                    <br>
                                                    <br>
                                                    <font color=#550055>
                                                      now is the time to clean up the training corpora, for sure.
                                                      <br>
                                                      <br>
                                                      the 3K list you were using was derived from the original SM89 model.  That list included all monosyllabic words in the Kucera and Francis corpus, which dates from the 1960s.  (In case it is helpful, I am attaching a longer list of monosyllabic words.   it includes a lot more plurals and words that were missing from KF.)
                                                      <br>
                                                      <br>
                                                      the 3K list has a lot of oddities.
                                                      <br>
                                                      <br>
                                                      it is missing many common words, and it includes words that are either obscure (because they fell out of use) or highly unusual or even misspelled.
                                                      <br>
                                                      <br>
                                                      It includes both singular and plural forms of some words but not others.  It includes verbs like MAKE and MAKES but the inflected form is included for only some verbs.
                                                      <br>
                                                      <br>
                                                      there are words like JEANS which almost never appear in the singular.
                                                      <br>
                                                      <br>
                                                      it includes words like NICHE that people pronounce two different ways (Neesh and Nitch).
                                                      <br>
                                                      <br>
                                                      it includes a few homographs like WIND, which were given one pronunciation.  with semantics in the model, it could be trained on both pronunciations (which are associated with different meanings).
                                                      <br>
                                                      <br>
                                                      <br>
                                                      so, what to do to keep it simple but not be unattentive to these idiosyncracies?
                                                      <br>
                                                      <br>
                                                      In the attached list I put in bold words to delete.
                                                      <br>
                                                      <br>
                                                      I put a few in italics.  they illustrate questionable ones, but I did not mark all of them.  whether to include them depends on what we decide about issues mentioned above.  include plurals or not?  include verbs like MAKES or not?
                                                      <br>
                                                      <br>
                                                      the noun plurals and inflected verbs like MAKES (there are some past tenses too) interact with morphological differences between AAE and SAE.  the inflections tend to get dropped because of the morphology  (&quot;He make a million dollars&quot;,  &quot;Them boy [plural] in trouble.&quot;)   I&#39;m not sure if these two constraints always coincide or not.
                                                      <br>
                                                      <br>
                                                      Maryellen, do you have any suggestion here?  should we just allow these inflections in the set and see what happens?
                                                      <br>
                                                      <br>
                                                      <br>
                                                      <br>
                                                      my recommendation:  get rid of the obscure/foreign words and the ones for which people don&#39;t agree on the pronunciation like NICHE.  also a few offensive words that can be safely excluded.
                                                      <br>
                                                      decide whether to train the homographs like WIND with two meanings and two pronunciations.
                                                      <br>
                                                      <br>
                                                      the rest: it doesn&#39;t much matter as long as we do something consistent.
                                                      <br>
                                                      <br>
                                                      <br>
                                                      MSS
                                                      <br>
                                                      <br>
                                                    </font>
                                                  </blockquote>
                                                </div>
                                                <br>
                                              </div>
                                            </blockquote>
                                          </div>
                                          <br>
                                          <div>
                                            <div style="color:rgb(0,0,0);font-family:Helvetica;font-size:medium;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:-webkit-auto;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                              Mark S. Seidenberg
                                              <br>
                                              Hilldale Professor
                                              <br>
                                              Donald O. Hebb Professor
                                              <br>
                                              Department of Psychology
                                              <br>
                                              University of Wisconsin-Madison
                                              <br>
                                              <br>
                                              1202 W. Johnson St.
                                              <br>
                                              Madison WI 53706
                                              <br>
                                              <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499517957293000&amp;usg=AFQjCNEn4tPQkkBlQOcgfEKU5EoB32VeXg">
                                                http://lcnl.wisc.edu
                                              </a>
                                              <br>
                                            </div>
                                          </div>
                                          <br>
                                        </div>
                                      </div>
                                      <br>
                                    </blockquote>
                                  </div>
                                  <font color=#888888>
                                    <br>
                                    <br clear="all">
                                    <div>
                                      <br>
                                    </div>
                                    --
                                    <br>
                                    Wish you happy always!
                                    <br>
                                    <br>
                                    Lang Chen
                                    <br>
                                    <br>
                                    Knowledge and Concepts Lab
                                    <br>
                                    Department of Psychology
                                    <br>
                                    Univ. of Wisconsin-Madison
                                  </font>
                                </div>
                              </font>
                            </div>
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
                Fri, May 2, 2014 at 6:00 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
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
                                  Thanks Mark!
                                </div>
                                <div style='padding:5 0'>
                                  <font size=1 color=#888888>
                                    [Quoted text hidden]
                                  </font>
                                </div>
                              </font>
                            </div>
                      </table>
        </table>
        <hr>
        <table width=100% cellpadding=0 cellspacing=0 border=0 class="message">
          <tr>
            <td>
              <font size=-1>
                <b>
                  Mark Seidenberg
                </b>
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 2, 2014 at 8:06 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                <div style="word-wrap:break-word">
                                  <br>
                                  <div>
                                    <font color=#550055>
                                      <div>
                                        On May 2, 2014, at 11:59 AM, Lang Chen &lt;
                                        <a href="mailto:halleycl@gmail.com" target="_blank">
                                          halleycl@gmail.com
                                        </a>
                                        &gt; wrote:
                                      </div>
                                      <br class="m_-6689523231847621250Apple-interchange-newline">
                                      <blockquote type="cite">
                                        <div dir="ltr">
                                          Thanks, Mark. I have some thoughts or maybe questions about the undecided issues.
                                          <div>
                                            1. homographs: we can definitely assign two totally different sets of sem representations to the same word. But in the current Sem-Phon model, they will be just like other homophones (in the long run, when we have ortho in the model, situation will be different). Also, the frequency associated with each word should be the raw counts of each printed word out of like 1 million words (I guess) regardless of the meanings. Therefore, the frequency number for homographs like WIND will be the combined ortho frequency for both meanings. Is this correct? If so, during the training, should we just simply divide the current frequency number by the number of meanings the homographs have? Obviously, it is not accurate, and I am not sure how trivial or important this frequency issue is.
                                          </div>
                                        </div>
                                      </blockquote>
                                      <div>
                                        <br>
                                      </div>
                                    </font>
                                    all of this is exactly correct, and reasonable.  you can split the frequency, yes, but if you are interested:  the later francis and kucera (NOT Kucera and Francis) corpus provided a further frequency breakdown, which included estimates for different senses of words.  I am attaching it.  you are now proud owners of both the KF and FK corpora.  here is the entry for WIND:
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <p class="m_-6689523231847621250MsoPlainText">
                                    wind                     
                                      noun                     74-14-049                 
                                    <br>
                                      
                                    <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                    </span>
                                    wind                     NN           54-14-036                     
                                    <wbr>
                                              
                                      <br>
                                            Wind                  NN-TL         2-02-002                      
                                      <wbr>
                                               
                                        <br>
                                          
                                        <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                        </span>
                                        winds                    NNS          16-07-013                   
                                        <wbr>
                                                    
                                          <br>
                                                Winds                 NNS-TL        2-01-001                      
                                          <wbr>
                                                   
                                            <br>
                                            wind                        verb                     29-10-025                 
                                            <br>
                                              
                                            <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                            </span>
                                            wind                     VB            7-06-007                              
                                            <br>
                                              
                                            <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                            </span>
                                            winds                    VBZ           3-03-003                      
                                            <wbr>
                                                     
                                              <br>
                                                
                                              <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                              </span>
                                              wound                    VBD           7-04-007                      
                                              <wbr>
                                                       
                                                <br>
                                                  
                                                <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                                </span>
                                                wound                    VBN           3-03-003                              
                                                <br>
                                                  
                                                <span class="m_-6689523231847621250Apple-tab-span" style="white-space:pre-wrap">

                                                </span>
                                                winding                  VBG           9-06-007                      
                                                <wbr>
                                                         
                                    </p>
                                    <div>
                                      <br>
                                    </div>
                                    it&#39;s a little hard to decipher, but you could use the frequency for WIND-NN and the freq for WIND-verb, which are different.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    it&#39;s not a crucial issue though.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                  </div>
                                </div>
                                <br/>
                                <div style="word-wrap:break-word">
                                  <div>
                                    <br>
                                    <blockquote type="cite">
                                      <div dir="ltr">
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          2. Inflected words: I am inclined to excluded those words as well, but we need to estimate its effect on the number of words with AAE pronunciations. Clearly, MAKES and SEEDS will be applied with the cluster reduction rule. Need to see how many of words we still have after excluding them. I do think this decision matters.
                                        </div>
                                      </div>
                                    </blockquote>
                                    <div>
                                      <br>
                                    </div>
                                    I had mixed feelings about this for this reason:
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    in some (most?) cases, two dialect differences coincide:  the morphological difference (MAKES is pronounced MAKE) and the phonological one (deletion of final consonant).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    is this because the morphological difference is a by-product of the phonological reduction process?
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    in any case, these words are interesting.  I just thought we&#39;d have to save this for a separate investigation, because the issues are nontrivial.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    MSS
                                  </div>
                                  <div>
                                    <br>
                                    <blockquote type="cite">
                                      <div dir="ltr">
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          Lang
                                        </div>
                                      </div>
                                      <div class="gmail_extra">
                                        <br>
                                        <br>
                                        <div class="gmail_quote">
                                          On Fri, May 2, 2014 at 11:39 AM, Mark Seidenberg
                                          <span dir="ltr">
                                            &lt;
                                            <a href="mailto:seidenberg@wisc.edu" target="_blank">
                                              seidenberg@wisc.edu
                                            </a>
                                            &gt;
                                          </span>
                                          wrote:
                                          <br>
                                          <blockquote class="gmail_quote" style="margin:0 0 0 .8ex;border-left:1px #ccc solid;padding-left:1ex">
                                            <div style="word-wrap:break-word">
                                              here&#39;s a commented, corrected list.
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                be careful because the final letter got left off in a few words when I created the list.  (don&#39;t use this as the actual list of stimuli because of this.)
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                to do for sure;
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                1. delete obscure, misspelled, foreign words.  I marked several.  they&#39;re in bold
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                2. delete a couple of words where the word has two pronunciations like NICHE.  I think I marked a couple of these.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                3. decide what to do about homographs like WIND.  two pronunciations, two meanings. in the original list, only one pronunciation was included.  train on both alternatives now that we have semantics?
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                I flagged most of these; I could have missed some.  whatever.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                4. decide what to do about inflected items.  these include verbs like MAKE-MAKES, a few past tenses, and some that have the -s inflection that could be either plural nouns or second person inflected verbs like SEED-SEEDS (could be nouns or verbs)
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                5. decide what to do for items where the inflected form (e.g., plural) is included but the singular is not.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                I tried to flag as many of these as possible but will have missed some.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                for the inflected items, my inclination is to just delete all of them.  they aren&#39;t central to the main issue being addressed here.  we will design a different corpus to look at morphological differences, in the future.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                there are few items like JEANS that almost never appear in the singular, which could be kept.  but it doesn&#39;t much matter.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                to replace these items you could add some high frequency obvious words that weren&#39;t in KF.  they can be obtained from the longer list I sent you.
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                MSS
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                              <div>
                                                <div>
                                                </div>
                                              </div>
                                            </div>
                                            <br>
                                            <div style="word-wrap:break-word">
                                              <div>
                                                <blockquote type="cite">
                                                  <div class="gmail_extra">
                                                    <div class="gmail_quote">
                                                      <blockquote class="gmail_quote" style="margin:0px 0px 0px 0.8ex;border-left-width:1px;border-left-color:rgb(204,204,204);border-left-style:solid;padding-left:1ex">
                                                        <br>
                                                        <br>
                                                        <br>
                                                        <br>
                                                        <br>
                                                        now is the time to clean up the training corpora, for sure.
                                                        <br>
                                                        <br>
                                                        the 3K list you were using was derived from the original SM89 model.  That list included all monosyllabic words in the Kucera and Francis corpus, which dates from the 1960s.  (In case it is helpful, I am attaching a longer list of monosyllabic words.   it includes a lot more plurals and words that were missing from KF.)
                                                        <br>
                                                        <br>
                                                        the 3K list has a lot of oddities.
                                                        <br>
                                                        <br>
                                                        it is missing many common words, and it includes words that are either obscure (because they fell out of use) or highly unusual or even misspelled.
                                                        <br>
                                                        <br>
                                                        It includes both singular and plural forms of some words but not others.  It includes verbs like MAKE and MAKES but the inflected form is included for only some verbs.
                                                        <br>
                                                        <br>
                                                        there are words like JEANS which almost never appear in the singular.
                                                        <br>
                                                        <br>
                                                        it includes words like NICHE that people pronounce two different ways (Neesh and Nitch).
                                                        <br>
                                                        <br>
                                                        it includes a few homographs like WIND, which were given one pronunciation.  with semantics in the model, it could be trained on both pronunciations (which are associated with different meanings).
                                                        <br>
                                                        <br>
                                                        <br>
                                                        so, what to do to keep it simple but not be unattentive to these idiosyncracies?
                                                        <br>
                                                        <br>
                                                        In the attached list I put in bold words to delete.
                                                        <br>
                                                        <br>
                                                        I put a few in italics.  they illustrate questionable ones, but I did not mark all of them.  whether to include them depends on what we decide about issues mentioned above.  include plurals or not?  include verbs like MAKES or not?
                                                        <br>
                                                        <br>
                                                        the noun plurals and inflected verbs like MAKES (there are some past tenses too) interact with morphological differences between AAE and SAE.  the inflections tend to get dropped because of the morphology  (&quot;He make a million dollars&quot;,  &quot;Them boy [plural] in trouble.&quot;)   I&#39;m not sure if these two constraints always coincide or not.
                                                        <br>
                                                        <br>
                                                        Maryellen, do you have any suggestion here?  should we just allow these inflections in the set and see what happens?
                                                        <br>
                                                        <br>
                                                        <br>
                                                        <br>
                                                        my recommendation:  get rid of the obscure/foreign words and the ones for which people don&#39;t agree on the pronunciation like NICHE.  also a few offensive words that can be safely excluded.
                                                        <br>
                                                        decide whether to train the homographs like WIND with two meanings and two pronunciations.
                                                        <br>
                                                        <br>
                                                        the rest: it doesn&#39;t much matter as long as we do something consistent.
                                                        <br>
                                                        <br>
                                                        <br>
                                                        MSS
                                                        <br>
                                                        <br>
                                                      </blockquote>
                                                    </div>
                                                    <br>
                                                  </div>
                                                </blockquote>
                                              </div>
                                              <br>
                                              <div>
                                                <div style="font-family:Helvetica;font-size:medium;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:-webkit-auto;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                                  Mark S. Seidenberg
                                                  <br>
                                                  Hilldale Professor
                                                  <br>
                                                  Donald O. Hebb Professor
                                                  <br>
                                                  Department of Psychology
                                                  <br>
                                                  University of Wisconsin-Madison
                                                  <br>
                                                  <br>
                                                  1202 W. Johnson St.
                                                  <br>
                                                  Madison WI 53706
                                                  <br>
                                                  <a href="http://lcnl.wisc.edu/" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu/&amp;source=gmail&amp;ust=1499517957347000&amp;usg=AFQjCNHPbJ8g7RyDXSfVww-cKEAfUx8bdA">
                                                    http://lcnl.wisc.edu
                                                  </a>
                                                  <br>
                                                </div>
                                              </div>
                                              <br>
                                            </div>
                                            <br>
                                          </blockquote>
                                        </div>
                                        <br>
                                        <br clear="all">
                                        <div>
                                          <br>
                                        </div>
                                        --
                                        <br>
                                        Wish you happy always!
                                        <br>
                                        <br>
                                        Lang Chen
                                        <br>
                                        <br>
                                        Knowledge and Concepts Lab
                                        <br>
                                        Department of Psychology
                                        <br>
                                        Univ. of Wisconsin-Madison
                                      </div>
                                    </blockquote>
                                  </div>
                                  <br>
                                  <div>
                                    <div style="color:rgb(0,0,0);font-family:Helvetica;font-size:medium;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:-webkit-auto;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                      Mark S. Seidenberg
                                      <br>
                                      Hilldale Professor
                                      <br>
                                      Donald O. Hebb Professor
                                      <br>
                                      Department of Psychology
                                      <br>
                                      University of Wisconsin-Madison
                                      <br>
                                      <br>
                                      1202 W. Johnson St.
                                      <br>
                                      Madison WI 53706
                                      <br>
                                      <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499517957347000&amp;usg=AFQjCNGCQcdTN1rnacJbqsWgJJVQAQdOmA">
                                        http://lcnl.wisc.edu
                                      </a>
                                      <br>
                                    </div>
                                  </div>
                                  <br>
                                </div>
                                <br/>
                              </font>
                            </div>
                            <br clear=all>
                            <div style="width:50%;border-top:2px #AAAAAA solid">
                            </div>
                            <table class=att cellspacing=0 cellpadding=5 border=0>
                              <tr>
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=145be55558dbe7f8&amp;attid=0.0.1.1&amp;disp=inline&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/txt.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          <a href="https://github.com/crcox/aae/files/1131621/fk.alpha.txt">fk.alpha.txt</a>
                                        </b>
                                        <br/>
                                        6213K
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 2, 2014 at 8:13 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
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
                                  I am awfully proud of myself to have both KF and FK corpora O(∩_∩)O ! (Sorry...so into these awesome emoticons created by my Chinese typing software recently..I have to use it EVERYWHERE!). 
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Chris and I will discuss how to solve the problems of homographs and plural/3rd person inflections. Will keep you updated.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Lang
                                  </div>
                                </div>
                                <div class="gmail_extra">
                                  <br>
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
                                      <div style="word-wrap:break-word">
                                        <div>
                                          <br>
                                          <blockquote type="cite">
                                            <div dir="ltr">
                                              <div>
                                                <br>
                                              </div>
                                              <font color=#550055>
                                                <div>
                                                  2. Inflected words: I am inclined to excluded those words as well, but we need to estimate its effect on the number of words with AAE pronunciations. Clearly, MAKES and SEEDS will be applied with the cluster reduction rule. Need to see how many of words we still have after excluding them. I do think this decision matters.
                                                </div>
                                              </font>
                                            </div>
                                          </blockquote>
                                          <div>
                                            <br>
                                          </div>
                                          I had mixed feelings about this for this reason:
                                        </div>
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          in some (most?) cases, two dialect differences coincide:  the morphological difference (MAKES is pronounced MAKE) and the phonological one (deletion of final consonant).
                                        </div>
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          is this because the morphological difference is a by-product of the phonological reduction process?
                                        </div>
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          in any case, these words are interesting.  I just thought we&#39;d have to save this for a separate investigation, because the issues are nontrivial.
                                        </div>
                                        <div>
                                          <br>
                                        </div>
                                        <div>
                                          MSS
                                        </div>
                                        <div style='padding:5 0'>
                                          <font size=1 color=#888888>
                                            [Quoted text hidden]
                                          </font>
                                        </div>
                                      </div>
                                      <br>
                                    </blockquote>
                                  </div>
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
                                  </div>
                                </div>
                              </font>
                            </div>
                      </table>
        </table>
        <hr>
        <table width=100% cellpadding=0 cellspacing=0 border=0 class="message">
          <tr>
            <td>
              <font size=-1>
                <b>
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Sat, May 3, 2014 at 11:27 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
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
                                  Hi all,
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                        Following Mark&#39;s suggestion, we take out all idiosyncratic words and unsure inflection words, and the 3k set shrink a little bit from 2881 to 2849 words. The following is the descriptive data if we applied the previously-agreed AAE rules:
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <div>
                                      SUMMARY OF CHANGES
                                    </div>
                                    <div>
                                      devoice (total: 323)
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                    <div>
                                       |  z--&gt;s:  70 |  v--&gt;f:  48 |  b--&gt;p:  51 |
                                    </div>
                                    <div>
                                       |  d--&gt;t: 154 |
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      reduction_cc (total: 430)
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                    <div>
                                       | z_drop:  10 | s_drop:  82 | d_drop:  95 |
                                    </div>
                                    <div>
                                       | t_drop: 243 |
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      reduction_pv (total: 137)
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                    <div>
                                       | r_drop: 137 |
                                    </div>
                                    <div>
                                       +----------------------------
                                      <wbr>
                                        -------------+
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In total, there are 890 words affected (31.2%). In the whole 3k corpus, the homophone proportion is:
                                  </div>
                                  <div>
                                    <div>
                                      Homophones:
                                    </div>
                                    <div>
                                       +---------------+
                                    </div>
                                    <div>
                                       |  SAE  |  AAE  |
                                    </div>
                                    <div>
                                       |  205  |  537  |
                                    </div>
                                    <div>
                                       +---------------+
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Based on this 3k set, we picked out 500 words for training (see attached):
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <div>
                                      Any change: 250 (total number of words with AAE phon)
                                    </div>
                                    <div>
                                            Devoicing: 95
                                    </div>
                                    <div>
                                       Reduction (cc): 110
                                    </div>
                                    <div>
                                       Reduction (pv): 45
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      Homophones:
                                    </div>
                                    <div>
                                       +---------------+
                                    </div>
                                    <div>
                                       |  SAE  |  AAE  |
                                    </div>
                                    <div>
                                       |   29  |   46  |
                                    </div>
                                    <div>
                                       +---------------+
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In this set, there are two homographs: LEAD and WOUND. I am planning to delete them from the current training.
                                  </div>
                                  <div>
                                     
                                  </div>
                                  <div>
                                    Let me know if you have any question.
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      Lang
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                  </font>
                                </div>
                                <div class="gmail_extra">
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
                                  </div>
                                  <font color=#550055>
                                    --
                                    <br>
                                    Wish you happy always!
                                    <br>
                                    <br>
                                    Lang Chen
                                    <br>
                                    <br>
                                    Knowledge and Concepts Lab
                                    <br>
                                    Department of Psychology
                                    <br>
                                    Univ. of Wisconsin-Madison
                                  </font>
                                </div>
                              </font>
                            </div>
                            <br clear=all>
                            <div style="width:50%;border-top:2px #AAAAAA solid">
                            </div>
                            <table class=att cellspacing=0 cellpadding=5 border=0>
                              <tr>
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=145c4335d1f9e82d&amp;attid=0.1&amp;disp=inline&amp;realattid=f_hurhea3z2&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/txt.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          <a href="https://github.com/crcox/aae/files/1131611/500dict_with_aae.txt">500dict_with_aae.txt</a>
                                        </b>
                                        <br/>
                                        24K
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
                  Mark Seidenberg
                </b>
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Sun, May 4, 2014 at 7:12 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
                    </div>
                    <div>
                      Cc: Chris Cox &lt;cox.crc@gmail.com&gt;, Maryellen Macdonald &lt;mcmacdonald@wisc.edu&gt;
                    </div>
                  </font>
                  <tr>
                    <td colspan=2>
                      <table width=100% cellpadding=12 cellspacing=0 border=0>
                        <tr>
                          <td>
                            <div style="overflow: hidden;">
                              <font size=-1>
                                <div style="word-wrap:break-word">
                                  seems good to me.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    MSS
                                  </div>
                                  <div>
                                    <br>
                                    <div>
                                      <div style='padding:5 0'>
                                        <font size=1 color=#888888>
                                          [Quoted text hidden]
                                        </font>
                                      </div>
                                      <blockquote type="cite">
                                        <div style='padding:5 0'>
                                          <font size=1 color=#888888>
                                            [Quoted text hidden]
                                          </font>
                                        </div>
                                        <span>
                                          &lt;500dict_with_aae.txt&gt;
                                        </span>
                                      </blockquote>
                                    </div>
                                    <font color=#550055>
                                      <br>
                                      <div>
                                        <div style="color:rgb(0,0,0);font-family:Helvetica;font-size:medium;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:-webkit-auto;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                          Mark S. Seidenberg
                                          <br>
                                          Hilldale Professor
                                          <br>
                                          Donald O. Hebb Professor
                                          <br>
                                          Department of Psychology
                                          <br>
                                          University of Wisconsin-Madison
                                          <br>
                                          <br>
                                          1202 W. Johnson St.
                                          <br>
                                          Madison WI 53706
                                          <br>
                                          <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499517957331000&amp;usg=AFQjCNHKCdrDkEEwrzbL0nLWOMFZoy_bGg">
                                            http://lcnl.wisc.edu
                                          </a>
                                          <br>
                                        </div>
                                      </div>
                                      <br>
                                    </font>
                                  </div>
                                </div>
                              </font>
                            </div>
                      </table>
        </table>
      </div>
    </div>
  </body>
</html>
