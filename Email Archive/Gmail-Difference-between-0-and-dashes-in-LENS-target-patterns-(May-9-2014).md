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
                  difference between 0 and - in lens
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                4 messages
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
                Fri, May 9, 2014 at 5:20 AM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  <div>
                                    Hi Lang,
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I was just noticing that everywhere except during the first event inactive units are set to - rather than the default, 0. What is the consequence of this? 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Here is an example trial, for reference.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      name: ache_PhonOnly_AAE
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      freq: 0.051962
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      3 [0-2 min: 2 max: 2]
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      [0] i: 87 88 92 94 104 106 t: {-}*
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      [1] i: {-}* t: {-}*
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      [2] i: {-}* t: {-} 250-449 {1} 87 88 92 94 104 106 ;
                                    </font>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Thanks!
                                  </div>
                                  <font color=#888888>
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 9, 2014 at 5:40 AM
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
                                <div dir="ltr">
                                  0 means the unit should be turned off and the error derivatives will be calculated, but - means there is no target on the unit so that no error derivatives will be computed for those weights connecting that unit. Therefore, in the example, the first event will provide the external inputs to the model but no teaching signal is provdied. and the second event has no input and teaching signal so that the model is allowed to free cycle. The third event specifies the target and provides teaching signals to compute the error derivatives but no input is clamped.
                                </div>
                                <div class="gmail_extra">
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
                                  </div>
                                  <font color=#888888>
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
                Fri, May 9, 2014 at 2:24 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  Got it! Thanks!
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Fri, May 9, 2014 at 3:31 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
                    </div>
                    <div>
                      Cc: M Seidenberg &lt;seidenberg@wisc.edu&gt;, &quot;Maryellen C. MacDonald&quot; &lt;mcmacdonald@wisc.edu&gt;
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
                                  I have started the simulation training on SAE and AAE (separately) corpora today. There are two major differences in this training procedure from the previous one: (a) we used all 250 phon features for the 500 words this time whereas in the previous one, I have tossed out those unused phon features and reduced the feature space to 63; (b) I chose 500 high frequent words last time but the corpora we use this time have a wider range on the word frequency. I have run one simulation last night on the SAE corpus, it turns out that the model can learn the mapping between Phon and Sem relatively fast, although the time was doubled compared to the previous simulation.
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    We should be able to see some preliminary results next week.
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      Lang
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
      </div>
    </div>
  </body>
</html>
