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
                  meeting tomorrow
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                6 messages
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, May 6, 2015 at 6:46 AM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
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
                                  Hi Mark,
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Sorry, this day got to be overwhelming. I just rooted out a problem I was having on the modeling side (not a major issue, I was just telling the model to do the wrong thing and not realizing it...). I have machinery to produce some figures, which I&#39;ll do first thing in the morning when my corrected tests are finished running.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    As a reminder: 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I began with a 3000 word corpus, which we are treating as SAE. Each word has a phonological transcriptions(originally created by Mike Harm?), and a 200-unit binary semantic pattern (Harm again?).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I applied 3 rules to the words in this corpus to generate an AAE variance: devoicing, consonant cluster reduction, and post-vocalic reduction.
                                  </div>
                                  <div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      # Devoicing
                                    </div>
                                    <div>
                                      # Rule 1: Final phonemes /b/, /d/, /v/, or /z/ replaced with /p/, /t/,
                                    </div>
                                    <div>
                                      # /f/, and /s/, respectively, if preceded by a vowel.
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      # Consonant Cluster Reduction
                                      <br>
                                    </div>
                                    <div>
                                      # Rule 2: If a word ends with a consonant cluster, and the cluster ends
                                    </div>
                                    <div>
                                      # with /t/ /d/ /s/ or /z/, drop it.
                                    </div>
                                  </div>
                                  <div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      # Post-vocalic Reduction
                                    </div>
                                    <div>
                                      # Rule 3: If a word ends with a vowel followed by an /r/, drop the /r/.
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Then I selected 500 words, such that there were 20 homophone pairs in the SAE pronunciation, and either 250 (deep) or 125 (shallow) words with a different pronunciation in AAE. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <b>
                                      The composition of the deep and shallow AAE datasets are
                                    </b>
                                    :
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <u>
                                      Deep
                                    </u>
                                  </div>
                                  <div>
                                    <div>
                                      devoiced: 94
                                    </div>
                                    <div>
                                      postvocalic_reduction: 45
                                    </div>
                                    <div>
                                      consonant_cluster_reduction: 111
                                    </div>
                                    <div>
                                      wordsWithChanges: 250
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <u>
                                      Shallow
                                    </u>
                                  </div>
                                  <div>
                                    <div>
                                      devoiced: 47
                                    </div>
                                    <div>
                                      postvocalic_reduction: 23
                                    </div>
                                    <div>
                                      consonant_cluster_reduction: 55
                                    </div>
                                    <div>
                                      wordsWithChanges: 125
                                    </div>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    At this point I have 4 datasets: deep and shallow SAE and AAE datasets, where deep and shallow datasets contain different words.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    The final preparation step was to make dialect variants of the SAE and AAE pronunciations. This was done by randomly perturbing the binary patterns associated with each phoneme such that each phoneme remained closer its original pronunciation than to any other phoneme, and then regenerating the phonological patterns for each dataset. A weak dialect was derived by performing this operation on vowels only, and a strong dialect was dereived by performing this operation on both vowels and consonants.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Now there are 12 datasets: deep and shallow SAE and AAE datasets x 3 dialects (the unaltered phonemes constitute the &quot;standard&quot; dialect).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <b>
                                      Models trained
                                    </b>
                                  </div>
                                  <div>
                                    I trained up 10 iterations of each of the following, with random initial weights. All are learning the Phon to Sem mapping (with warm-starting to help differentiate homophones). Models were trained to 85% accuracy, where accuracy means &quot;all output units are on the right side of .5&quot;.
                                  </div>
                                  <div>
                                    <ul>
                                      <li>
                                        AAE_shallow
                                      </li>
                                      <li>
                                        AAE_deep
                                      </li>
                                      <li>
                                        SAE_shallow
                                      </li>
                                      <li>
                                        SAE_deep
                                      </li>
                                    </ul>
                                    <div>
                                      <b>
                                        Tests
                                      </b>
                                    </div>
                                  </div>
                                  <div>
                                    Each of the models above were evaluated by testing (and subsequently training on)
                                  </div>
                                  <div>
                                    <ol>
                                      <li>
                                        The other &quot;language&quot;
                                      </li>
                                      <li>
                                        The weak dialect
                                      </li>
                                      <li>
                                        The strong dialect
                                      </li>
                                    </ol>
                                    <div>
                                      <b>
                                        Initial results
                                      </b>
                                    </div>
                                  </div>
                                  <div>
                                    SAE and AAE models are trained equally quickly. 
                                  </div>
                                  <div>
                                    Models generalize worse to the other language than to a dialect of the same language.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I&#39;ll generate some figures in the morning. Looking forward to meeting,
                                  </div>
                                  <div>
                                    Chris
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
                  Mark Seidenberg
                </b>
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, May 6, 2015 at 7:08 AM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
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
                                  OK, thanks.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    MSS
                                  </div>
                                  <div>
                                    <div style='padding:5 0'>
                                      <font size=1 color=#888888>
                                        [Quoted text hidden]
                                      </font>
                                    </div>
                                    <div>
                                      <div>
                                        <div style="text-align:-webkit-auto;word-wrap:break-word">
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
                                          <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523113467000&amp;usg=AFQjCNH1is7VqL6Mqp73o1GWydc9EsLhHQ">
                                            http://lcnl.wisc.edu
                                          </a>
                                        </div>
                                        <div style="text-align:-webkit-auto;word-wrap:break-word">
                                          <br>
                                        </div>
                                        <div style="text-align:-webkit-auto;word-wrap:break-word">
                                          On sabbatical at Stanford University, 2014-2015 academic year
                                        </div>
                                      </div>
                                    </div>
                                    <br>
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, May 6, 2015 at 1:21 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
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
                                  Hi Mark,
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Something still seems off for the AAE tests---the AAE models look better on out-of-sample tests than the stopping criteria during the training phase. However, the SAE test hold the pattern that I thought I had yesterday. I am digging into this.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    The learning curve is plotting the increase in accuracy with training. Each training cycle is 10,000 epochs. To emphasize the difference in completion time between the deep and shallow variants of the corpus, and the similarity in completion time between the AAE and SAE pronunciations within each, see the time_to_done.png plot.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Thanks
                                  </div>
                                  <font color=#888888>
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
                                            <a target=_blank href="https://user-images.githubusercontent.com/2721307/27966915-f106b73a-6338-11e7-9f47-254b62be2530.png">
                                              <img class=thi src="https://user-images.githubusercontent.com/2721307/27966915-f106b73a-6338-11e7-9f47-254b62be2530.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href=https://user-images.githubusercontent.com/2721307/27966915-f106b73a-6338-11e7-9f47-254b62be2530.png>LearningCurve.png</a>
                                            </b>
                                            <br/>
                                            201K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">test_acc.png</a>
                                            </b>
                                            <br/>
                                            70K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">time_to_done.png</a>
                                            </b>
                                            <br/>
                                            51K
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
                Wed, May 6, 2015 at 4:54 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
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
                                  are you figuring this out or is it still unresolved?
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I don’t know what “deep” vs” “shallow” refers to with respect to SAE.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    MSS
                                  </div>
                                  <div>
                                    <br>
                                    <div>
                                      <blockquote type="cite">
                                        <div style='padding:5 0'>
                                          <font size=1 color=#888888>
                                            [Quoted text hidden]
                                          </font>
                                        </div>
                                        <div>
                                          <div style='padding:5 0'>
                                            <font size=1 color=#888888>
                                              [Quoted text hidden]
                                            </font>
                                          </div>
                                          <span id="m_-6574288901485627786cid:17B41DD4-98F9-42B5-9157-CFA810A86160">
                                            &lt;LearningCurve.png&gt;
                                          </span>
                                          <span id="m_-6574288901485627786cid:0DDB277B-041D-428E-9ACE-3469492164F4">
                                            &lt;test_acc.
                                            <wbr>
                                              png&gt;
                                          </span>
                                          <span id="m_-6574288901485627786cid:52526192-04E7-48F1-874B-A6E54A811EFD">
                                            &lt;time_to_done.png&gt;
                                          </span>
                                        </div>
                                      </blockquote>
                                    </div>
                                    <font color=#550055>
                                      <br>
                                      <div>
                                        <div>
                                          <div style="text-align:-webkit-auto;word-wrap:break-word">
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
                                            <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523113482000&amp;usg=AFQjCNEKAF7hiUBnjANTeYnRcCrhQW0iEQ">
                                              http://lcnl.wisc.edu
                                            </a>
                                          </div>
                                          <div style="text-align:-webkit-auto;word-wrap:break-word">
                                            <br>
                                          </div>
                                          <div style="text-align:-webkit-auto;word-wrap:break-word">
                                            On sabbatical at Stanford University, 2014-2015 academic year
                                          </div>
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
                Wed, May 6, 2015 at 4:59 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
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
                                  I&#39;m involved with some last minute details with the training grant going out later today, so my attention has been split. It is still unresolved at the moment.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    SAE_deep and AAE_deep have exactly the same words; SAE_shallow and AAE_shallow have exactly the same words; but SAE_deep and SAE_shallow have different words.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    It&#39;s an artifact of how I am creating the datasets---I applied that AAE rules to every word in the full 3000 words SAE set where it was possibile to be applied. The shallow and deep variants are complete different samples of words, with more or less of them being different between AAE and SAE.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I know this isn&#39;t the only or the best way this could have been done, it&#39;s just how I implemented it initially and I haven&#39;t gone back to change that aspect for the time being.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Would you like to meet by phone? I am ready to take your call.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Thanks
                                  </div>
                                  <font color=#888888>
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Mon, May 11, 2015 at 4:16 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Tim Rogers &lt;ttrogers@wisc.edu&gt;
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
                                  Ah sorry, this never sent ...
                                  <br>
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
                                  </div>
                                </div>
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d438cec626f71e&amp;attid=0.1&amp;disp=inline&amp;realattid=f_i9cplhod0&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d438cec626f71e&amp;attid=0.1&amp;disp=thd&amp;realattid=f_i9cplhod0&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              LearningCurve.png
                                            </b>
                                            <br/>
                                            201K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966918-f1199a1c-6338-11e7-81f2-f4e62b88cbc1.png">test_acc.png</a>
                                            </b>
                                            <br/>
                                            70K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966919-f11a5ca4-6338-11e7-9b69-9f39e4b9cf41.png">time_to_done.png</a>
                                            </b>
                                            <br/>
                                            51K
                                          </td>
                                        </tr>
                                      </table>
                                    </td>
                                  </tr>
                            </table>
                      </table>
        </table>
      </div>
    </div>
  </body>
</html>
