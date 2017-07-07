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
                  Modeling update
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                7 messages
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
                &lt;crcox@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, May 20, 2015 at 5:37 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Tim Rogers &lt;ttrogers@wisc.edu&gt;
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
                                    With Tim&#39;s guidance, the models have been vastly tuned and improved. We can discuss all the of the revisions, but the most important things are that it now learns phon--&gt;sem and sem--&gt;phon at the same time, and that it trains to a strict criteria in a matter of hours rather than days.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I&#39;ve attached figures that depict the performance of a model trained on the AAE corpus (with 500 words total, 250 of which are pronounced differently than SAE). Training stopped at once 95% of all patterns were exactly correct. By exactly correct, I mean that every unit that should be active has activation &gt; 0.5, and every unit that should not be has activation &lt; 0.5.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Note that, because the model is trained on both phon and sem, I can provide it with either kind of input and get outputs over both the phon and sem output units at the same time. In fact, another revision to the model is that the network is always tested on both phon and sem targets. By that I mean, if I provide a semantic input, I am testing both the model&#39;s ability to produce the correct pronunciation, and it&#39;s ability to maintain the semantic information over the duration of the trial.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    This is important to understanding each of the four bars. Each word is presented as a phonological and a semantic input. I can test, independently, whether the model is able to retain the input pattern and activate the correct other pattern.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    The height of each bar indicates the proportion of patterns that are gotten exactly correct
                                  </div>
                                  <div>
                                    In the AAE_AAE figure, you can see that the model learns very well. The most difficult thing, actually, is going from semantics to phonology. Phonology to semantics is learned considerably better.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In the AAE_SAE figure, I show how the model performs on SAE example patterns. Clearly it does a lot worse. Going from sem--&gt;phon is clearly the worst (it would almost have to be). But I think it is very interesting that phonological representations distort over time and about 12% are mispronounced, even when the input was a phonological pattern. Phon to sem is also bad.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    That all being said: assessing whether the pattern is
                                    <i>
                                      exactly
                                    </i>
                                    correct may be a little extreme. For example, if I relax the criterion to be &quot;pattern has 3 or fewer errors&quot;, test performance looks much better.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I&#39;ll have similar results for an SAE model, soon. Is there anything you would like to see right away?
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Thanks,
                                  </div>
                                  <div>
                                    Chris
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
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966921-f142556a-6338-11e7-8423-5e2bbee56559.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966921-f142556a-6338-11e7-8423-5e2bbee56559.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966921-f142556a-6338-11e7-8423-5e2bbee56559.png">AAE_AAE_500_250.png</a>
                                            </b>
                                            <br/>
                                            28K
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
href="https://user-images.githubusercontent.com/2721307/27966920-f141c14a-6338-11e7-8eba-7bbf0e3a37d6.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966920-f141c14a-6338-11e7-8eba-7bbf0e3a37d6.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966920-f141c14a-6338-11e7-8eba-7bbf0e3a37d6.png">AAE_SAE_500_250.png</a>
                                            </b>
                                            <br/>
                                            30K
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
href="https://user-images.githubusercontent.com/2721307/27966922-f142c2de-6338-11e7-90a6-fd3eae3e96df.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966922-f142c2de-6338-11e7-90a6-fd3eae3e96df.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966922-f142c2de-6338-11e7-90a6-fd3eae3e96df.png">AAE_SAE_500_250_w3.png</a>
                                            </b>
                                            <br/>
                                            29K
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
                Tue, May 26, 2015 at 12:13 AM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Tim Rogers &lt;ttrogers@wisc.edu&gt;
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
                                    Sorry for the delay on this. Here is what happens if you train up a model on SAE examples and test it on AAE examples. There is an interesting difference in the generalization performance (where by generalize, I refer to the models performance on the language it was not trained on).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I don&#39;t have a good explanation for the SAE generalization performance yet, which is why I took some time before replying. It&#39;s doing considerably better than AAE on phonology (but less good with semantics? I really haven&#39;t wrapped my head around this yet).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I am also including some plots, for AAE- and SAE-trained models. reporting the generalization performance as a function of which kind of difference exists between the SAE and AAE pronunciations of each word. 
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      Chris
                                    </div>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      <br>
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
                                    4 attachments
                                  </b>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.1&amp;disp=inline&amp;realattid=f_ia4frleu5&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.1&amp;disp=thd&amp;realattid=f_ia4frleu5&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              SAE_AAE_500_250.png
                                            </b>
                                            <br/>
                                            30K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.2&amp;disp=inline&amp;realattid=f_ia4frlfe6&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.2&amp;disp=thd&amp;realattid=f_ia4frlfe6&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              SAE_SAE_500_250.png
                                            </b>
                                            <br/>
                                            28K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.3&amp;disp=inline&amp;realattid=f_ia4if21w7&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.3&amp;disp=thd&amp;realattid=f_ia4if21w7&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              AAE_SAE_500_250_diff.png
                                            </b>
                                            <br/>
                                            31K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.4&amp;disp=inline&amp;realattid=f_ia4if2288&amp;safe=1&amp;zw">
                                              <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14d8d59d406e51ba&amp;attid=0.4&amp;disp=thd&amp;realattid=f_ia4if2288&amp;safe=1&amp;zw">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              SAE_AAE_500_250_diff.png
                                            </b>
                                            <br/>
                                            31K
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
                Tue, May 26, 2015 at 5:59 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Tim Rogers &lt;ttrogers@wisc.edu&gt;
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
                                    I know you need a report on this soon, but I think a meeting would be useful to discuss these results and what you would like to see before you go talk to the rest of the team.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Thanks,
                                  </div>
                                  <div>
                                    Chris
                                  </div>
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
                Tue, May 26, 2015 at 7:04 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;crcox@wisc.edu&gt;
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
                                  will get back to you about this later today.
                                  <div>
                                    <br>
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
                                          <span id="m_7136258715782626697cid:0F217D73-10D4-46C1-97C9-77845B64DA44@mountainview.gov">
                                            &lt;AAE_AAE_500_250.png&gt;
                                          </span>
                                          <span id="m_7136258715782626697cid:7DD8B02F-20C7-44BB-830B-9CDEB15A9461@mountainview.gov">
                                            &lt;AAE_SAE_
                                            <wbr>
                                              500_250.png&gt;
                                          </span>
                                          <span id="m_7136258715782626697cid:3E4126BD-DAC1-43E5-A015-E4633892A752@mountainview.gov">
                                            &lt;AAE_SAE_500_250_
                                            <wbr>
                                              w3.png&gt;
                                          </span>
                                        </div>
                                      </blockquote>
                                    </div>
                                    <br>
                                    <div>
                                      <div style="color:rgb(0,0,0);letter-spacing:normal;text-align:start;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px;word-wrap:break-word">
                                        <div style="text-align:-webkit-auto;word-wrap:break-word">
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
                                          1202 W. Johnson St.
                                          <br>
                                          Madison WI 53706
                                          <br>
                                          <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523186714000&amp;usg=AFQjCNErBYmAknYBlkN_7BLM6znHu2ES8g">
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
                Tue, May 26, 2015 at 7:17 PM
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
                                  Great, thanks!
                                  <br>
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
                &lt;msseidenberg@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Sun, May 31, 2015 at 7:31 PM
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
                                  what does “phon WS mean”
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <font color=#550055>
                                      <br>
                                      <div>
                                        <blockquote type="cite">
                                          <div>
                                            On May 25, 2015, at 4:13 PM, Chris Cox &lt;
                                            <a href="mailto:cox.crc@gmail.com" target="_blank">
                                              cox.crc@gmail.com
                                            </a>
                                            &gt; wrote:
                                          </div>
                                          <br class="m_-1520143430280035308Apple-interchange-newline">
                                          <div>
                                            <div dir="ltr" style="font-family:Helvetica;font-size:12px;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:start;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px">
                                              <div>
                                                <br class="m_-1520143430280035308Apple-interchange-newline">
                                                <br>
                                              </div>
                                              <div>
                                                <br>
                                              </div>
                                            </div>
                                            <div class="gmail_extra" style="font-family:Helvetica;font-size:12px;font-style:normal;font-variant:normal;font-weight:normal;letter-spacing:normal;line-height:normal;text-align:start;text-indent:0px;text-transform:none;white-space:normal;word-spacing:0px">
                                              <br>
                                              <div class="gmail_quote">
                                                On Wed, May 20, 2015 at 11:37 AM, Chris Cox
                                                <span class="m_-1520143430280035308Apple-converted-space">
                                                   
                                                </span>
                                                <span dir="ltr">
                                                  &lt;
                                                  <a href="mailto:crcox@wisc.edu" target="_blank">
                                                    crcox@wisc.edu
                                                  </a>
                                                  &gt;
                                                </span>
                                                <span class="m_-1520143430280035308Apple-converted-space">
                                                   
                                                </span>
                                                wrote:
                                                <br>
                                                <blockquote class="gmail_quote" style="margin:0px 0px 0px 0.8ex;border-left-width:1px;border-left-color:rgb(204,204,204);border-left-style:solid;padding-left:1ex">
                                                  <div dir="ltr">
                                                    Hi Mark,
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      With Tim&#39;s guidance, the models have been vastly tuned and improved. We can discuss all the of the revisions, but the most important things are that it now learns phon--&gt;sem and sem--&gt;phon at the same time, and that it trains to a strict criteria in a matter of hours rather than days.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      I&#39;ve attached figures that depict the performance of a model trained on the AAE corpus (with 500 words total, 250 of which are pronounced differently than SAE). Training stopped at once 95% of all patterns were exactly correct. By exactly correct, I mean that every unit that should be active has activation &gt; 0.5, and every unit that should not be has activation &lt; 0.5.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      Note that, because the model is trained on both phon and sem, I can provide it with either kind of input and get outputs over both the phon and sem output units at the same time. In fact, another revision to the model is that the network is always tested on both phon and sem targets. By that I mean, if I provide a semantic input, I am testing both the model&#39;s ability to produce the correct pronunciation, and it&#39;s ability to maintain the semantic information over the duration of the trial.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      This is important to understanding each of the four bars. Each word is presented as a phonological and a semantic input. I can test, independently, whether the model is able to retain the input pattern and activate the correct other pattern.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      The height of each bar indicates the proportion of patterns that are gotten exactly correct
                                                    </div>
                                                    <div>
                                                      In the AAE_AAE figure, you can see that the model learns very well. The most difficult thing, actually, is going from semantics to phonology. Phonology to semantics is learned considerably better.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      In the AAE_SAE figure, I show how the model performs on SAE example patterns. Clearly it does a lot worse. Going from sem--&gt;phon is clearly the worst (it would almost have to be). But I think it is very interesting that phonological representations distort over time and about 12% are mispronounced, even when the input was a phonological pattern. Phon to sem is also bad.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      That all being said: assessing whether the pattern is
                                                      <span class="m_-1520143430280035308Apple-converted-space">
                                                         
                                                      </span>
                                                      <i>
                                                        exactly
                                                        <span class="m_-1520143430280035308Apple-converted-space">
                                                           
                                                        </span>
                                                      </i>
                                                      correct may be a little extreme. For example, if I relax the criterion to be &quot;pattern has 3 or fewer errors&quot;, test performance looks much better.
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      I&#39;ll have similar results for an SAE model, soon. Is there anything you would like to see right away?
                                                    </div>
                                                    <div>
                                                      <br>
                                                    </div>
                                                    <div>
                                                      Thanks,
                                                    </div>
                                                    <div>
                                                      Chris
                                                    </div>
                                                  </div>
                                                </blockquote>
                                              </div>
                                              <br>
                                            </div>
                                            <br class="m_-1520143430280035308Apple-interchange-newline">
                                          </div>
                                        </blockquote>
                                      </div>
                                      <br>
                                    </font>
                                    <font color=#550055>
                                      <div>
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
                                        1202 W. Johnson St.
                                        <br>
                                        Madison WI 53706
                                        <br>
                                        <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499523186726000&amp;usg=AFQjCNEiishsLj1YEthf2esGrTxA_dsDuA">
                                          http://lcnl.wisc.edu
                                        </a>
                                        <br>
                                        <br>
                                        On sabbatical at Stanford University, 2014-2015 academic year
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
                Sun, May 31, 2015 at 7:33 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;msseidenberg@gmail.com&gt;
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
                                  It means that there was phonological input, as well as a semantic &quot;
                                  <u>
                                    w
                                  </u>
                                  arm
                                  <u>
                                    s
                                  </u>
                                  tart&quot;. The warm start representation is the mean over the 10 nearest semantic neighbors (excluding the target representation, itself.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I&#39;m working on those slides. With the wedding last night and Sunday Morning Chores, I&#39;m a little behind. But I am almost done.
                                  </div>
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
      </div>
    </div>
  </body>
</html>
