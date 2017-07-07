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
                  patterns unlearnable?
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
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Dec 10, 2014 at 2:13 PM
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
                                    I am looking at the model where we ignore word frequency. The error bounces around where it began with initial random weights, and does not decline. Is there a way to evaluate whether a set of mappings are unlearnable, formally?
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
                Wed, Dec 10, 2014 at 3:45 PM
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
                                  Ok, false alarm---after toying with things more, it looks like it will learn in the frequency-ignoring case. I don&#39;t know what it didn&#39;t like about switching from PROBABILISTIC to PERMUTED, but it completely crapped out. I rebuilt the network, explicitly defining the phonological output units as a hidden layer and removing the semantic input units (since we are just learning the phon --&gt; sem mapping) and now it&#39;s working fine and error is declining steadily. 
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    It&#39;s very hard to know what change will break things when it comes to Lens...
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
                Wed, Dec 10, 2014 at 4:25 PM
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
                                Not to my knowledge but those should be within bounds
                                <br />
                                <br />
                                Sent from my phone, source of all creative spelling and grammar.
                                <br />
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
                Wed, Dec 10, 2014 at 4:26 PM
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
                                <div dir="auto">
                                  <div>
                                    Argh 
                                    <font color=#550055>
                                      <br>
                                      <br>
                                      Sent from my phone, source of all creative spelling and grammar.
                                    </font>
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
                  Mark Seidenberg
                </b>
                &lt;seidenberg@wisc.edu&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Dec 10, 2014 at 4:58 PM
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
                                  assuming we are not going to talk this morning.  you sound like you are on track to getting the thing debugged.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    the patterns should be learnable.  the semantic representations are not weirdly mismatched to the phon representations.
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
                                          <a href="http://lcnl.wisc.edu" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://lcnl.wisc.edu&amp;source=gmail&amp;ust=1499519100752000&amp;usg=AFQjCNFcxuIFjJ6un-sawJhh4qpm65nqhw">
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
                Wed, Dec 10, 2014 at 5:04 PM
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
                                  Yes---the patterns are being learned. I still don&#39;t know what was wrong with the original attempt, but it&#39;s easy enough to specify the model and define the example files where un-needed input and output layers are either omitted or handled as hidden.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    The model has burst through our 50% ceiling. We are are 64% of items at criterion.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    So, this tells us a couple thing. The first is that they way I am specifying the models is okay, and my workflow is ok, and all the infrastructure seems to be producing good results. It also suggests that there might be an issue with the frequency distribution of the examples in our set of 500.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    There is still a chance that there is an issue with the analysis/plotting step, but I want to wait until this model is trained up and test the analysis script on this model that ignores word frequency before getting to worried about that.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    So, we probably do not need to talk---I think we&#39;re on the right track, and I&#39;ll funnel results your way as they come in.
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Dec 10, 2014 at 5:49 PM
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
                                    Here are some plots showing how the SAE phon --&gt; sem model that ignores word frequency and presents all examples equally frequently is doing so far. At the time of these plots, the model was reaching criterion for about 70% of the examples. In the future, I will not plot the model fits---the error curve looks much different than before. At first nothing reaches criterion (of course), then suddenly many things reach criterion, and after that point improvement on that metric gradually slows (but continues to improve all the same).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    So this is looking good. I have an AAE model running in parallel, but I started it substantially later in the morning so it will be a little while before there is anything to show for that one.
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
                                          <td>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14a3551d24aff7c6&amp;attid=0.1&amp;disp=attd&amp;realattid=f_i3izluuo0&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              criterion_Homophone_Language_
                                              <wbr />
                                                wdata.pdf
                                            </b>
                                            <br/>
                                            9K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14a3551d24aff7c6&amp;attid=0.2&amp;disp=attd&amp;realattid=f_i3izluv01&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              criterion_Rule_Language_wdata.
                                              <wbr />
                                                pdf
                                            </b>
                                            <br/>
                                            12K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14a3551d24aff7c6&amp;attid=0.3&amp;disp=attd&amp;realattid=f_i3izluv22&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              error_Homophone_Language_
                                              <wbr />
                                                wdata.pdf
                                            </b>
                                            <br/>
                                            9K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=14a3551d24aff7c6&amp;attid=0.4&amp;disp=attd&amp;realattid=f_i3izluv53&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/pdf.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              error_Rule_Language_wdata.pdf
                                            </b>
                                            <br/>
                                            12K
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
