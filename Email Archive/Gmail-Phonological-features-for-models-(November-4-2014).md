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
                  Phonological features for models
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                1 message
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
                Tue, Nov 4, 2014 at 8:27 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Mark Seidenberg &lt;seidenberg@wisc.edu&gt;
                    </div>
                    <div>
                      Cc: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                    Lang was doing a feature reduction step on the phonological codes that the model will be trained on, to most efficiently represent the 500 word subset without having lots of input units that never actually receive input. In case we change the subset of words, alter the AAE rules, etc, I want to be sure that I can implement this same process.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In short, a phonological code can look something like:
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    ___xxxx___
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Where _ corresponds to silence, and each x corresponds to some phoneme. Each phoneme maps to a 25 element binary vector that represents the similarity structure among phonemes. All words are defined using 10 phonological units (including units of silence, _).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Different words have different amounts of initial silence. Lang said this has to do with vowel centering the words. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Lang and I are talking about performing feature reduction in the following way. Let&#39;s assume a 3 word stimuli set that looks like 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      ___ups____
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      __tep_____
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      _ste______
                                    </font>
                                    <br>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      e 
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      = [
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      0 0 0 0 0 0 0 0 0 0 0 0 1 1 0 0 0 1 0 1 0 0 0 0 0]
                                    </span>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      p 
                                    </font>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      = [
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      1 0 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]
                                    </span>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      s 
                                    </font>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      = [
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      0 0 1 0 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]
                                    </span>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      t 
                                    </font>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      = [
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      0 0 1 0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]
                                    </span>
                                  </div>
                                  <div>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      u 
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      = [
                                    </span>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      0 0 0 0 0 0 0 0 0 0 0 0 1 0 0 1 1 0 0 1 0 1 0 0 0]
                                    </span>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <font face="arial, helvetica, sans-serif">
                                      We currently assume that these inputs can be reduced to:
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <div>
                                      <font face="courier new, monospace">
                                        __ups
                                        <br>
                                      </font>
                                    </div>
                                    <div>
                                      <font face="courier new, monospace">
                                        _tep_
                                        <br>
                                      </font>
                                    </div>
                                    <div>
                                      <font face="courier new, monospace">
                                        ste__
                                      </font>
                                    </div>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <div>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        e 
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        = [
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        0 0 0 0 1 1 0 0 1 1 0]
                                      </span>
                                    </div>
                                    <div>
                                      <font face="courier new, monospace">
                                        p 
                                      </font>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        = [
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        1 0 1 0 0 0 0 0 0 0 0]
                                      </span>
                                    </div>
                                    <div>
                                      <font face="courier new, monospace">
                                        s 
                                      </font>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        = [
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        0 1 0 1 0 0 0 0 0 0 0]
                                      </span>
                                    </div>
                                    <div>
                                      <font face="courier new, monospace">
                                        t 
                                      </font>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        = [
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        0 1 1 0 0 0 0 0 0 0 0]
                                      </span>
                                    </div>
                                    <div>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        u 
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        = [
                                      </span>
                                      <span style="font-family:&#39;courier new&#39;,monospace">
                                        0 0 0 0 1 0 1 1 0 1 1]
                                      </span>
                                    </div>
                                  </div>
                                  <div>
                                    <span style="font-family:&#39;courier new&#39;,monospace">
                                      <br>
                                    </span>
                                  </div>
                                  <div>
                                    <font face="arial, helvetica, sans-serif">
                                      without any loss of information. Unused phoneme positions, and unused binary elements, were removed.  After this reduction, the model will expect a maximum of 5 phonemes per word, and each phoneme is represented by an 11 element vector, for a total of 55 input units.
                                    </font>
                                  </div>
                                  <div>
                                    <font face="courier new, monospace">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <font face="arial, helvetica, sans-serif">
                                      Does this make sense? Are there other factors we are overlooking?
                                    </font>
                                  </div>
                                  <div>
                                    <font face="arial, helvetica, sans-serif">
                                      <br>
                                    </font>
                                  </div>
                                  <div>
                                    <font face="arial, helvetica, sans-serif">
                                      Thank you!
                                    </font>
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <font face="arial, helvetica, sans-serif">
                                        Chris
                                      </font>
                                    </div>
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
