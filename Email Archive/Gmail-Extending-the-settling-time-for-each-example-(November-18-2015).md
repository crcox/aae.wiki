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
                  Extending the settling time for each example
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
                Wed, Nov 18, 2015 at 4:48 AM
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
                                  <div>
                                    <div>
                                      Hi Mark,
                                      <br>
                                      <br>
                                    </div>
                                    I was able to look into the example duration issue tonight. I could be more rigorous about this, but so far I have developed some opinions. The error I am plotting and considering is over the phonological output units only, for an AAE trained model. Unhelpfully, in the plots I am showing the sensitivity (i.e., hit rate - false alarm rate), but the numbers I include below are actually proportion of error over all examples for each tick (not discriminating between whether the input was phonological or semantic). I am looking at this error because it is the metric I use for the stopping criterion. The sensitivity is more interesting when considering individual examples, which are also plotted along with the means.
                                    <br>
                                    <br>
                                  </div>
                                  <div>
                                    First: simply extending the length of the example, uniformly, also increases the amount of time that the input is present. As we have been doing it, the input is available until after the 6th tick. In my extended example, the input is present until after the 9th tick. Both look the same until the 9th tick, and then the extended window has an advantage... at first. But by the end of the example, the original setup has the lower error.
                                    <br>
                                    <br>
                                  </div>
                                  <div>
                                    So, from this I think it is fair to say that increased settling time isn&#39;t necessarily going to lead to lower error overall. However, there is an advantage to having the input present for longer. So, there is a bit of an interaction.
                                    <br>
                                    <br>
                                  </div>
                                  <div>
                                    My second opinion is just that, because there are many knobs to turn in addition to the overall length that will be relevant, and they all interact, finding the truly optimal setup would be a serious pain. Having played with this for a while tonight, I feel that what we have been doing is good enough and we shouldn&#39;t mess with it at this point. But we could talk about that.
                                    <br>
                                    <br>
                                  </div>
                                  <div>
                                    Chris
                                    <br>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      6 ticks per event (what we have been doing)
                                      <br>
                                    </span>
                                  </div>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                         tick error
                                      <br>
                                      1     1 1.000
                                      <br>
                                      2     2 0.666
                                      <br>
                                      3     3 0.611
                                      <br>
                                      4     4 0.508
                                      <br>
                                      5     5 0.503
                                      <br>
                                      6     6 0.500
                                      <br>
                                      7     7 0.500
                                      <br>
                                      8     8 0.500
                                      <br>
                                      9     9 0.505
                                      <br>
                                      10   10 0.513
                                      <br>
                                      11   11 0.509
                                      <br>
                                      12   12 0.497
                                      <br>
                                      13   13 0.477
                                      <br>
                                      14   14 0.452
                                      <br>
                                      15   15 0.437
                                      <br>
                                      16   16 0.428
                                      <br>
                                      17   17 0.422
                                      <br>
                                      18   18 0.427
                                    </span>
                                    <br>
                                    <span style="font-family:monospace,monospace">
                                      <br>
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                    9 ticks per event (extended window)
                                    <br>
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                         tick error
                                      <br>
                                      1     1 1.000
                                      <br>
                                      2     2 0.666
                                      <br>
                                      3     3 0.611
                                      <br>
                                      4     4 0.508
                                      <br>
                                      5     5 0.503
                                      <br>
                                      6     6 0.500
                                      <br>
                                      7     7 0.500
                                      <br>
                                      8     8 0.500
                                      <br>
                                      9     9 0.500
                                      <br>
                                      10   10 0.496
                                      <br>
                                      11   11 0.485
                                      <br>
                                      12   12 0.472
                                      <br>
                                      13   13 0.452
                                      <br>
                                      14   14 0.425
                                      <br>
                                      15   15 0.405
                                      <br>
                                      16   16 0.394
                                      <br>
                                      17   17 0.396
                                      <br>
                                      18   18 0.393
                                      <br>
                                      19   19 0.397
                                      <br>
                                      20   20 0.406
                                      <br>
                                      21   21 0.426
                                      <br>
                                      22   22 0.435
                                      <br>
                                      23   23 0.448
                                      <br>
                                      24   24 0.459
                                      <br>
                                      25   25 0.470
                                      <br>
                                      26   26 0.481
                                      <br>
                                      27   27 0.489
                                    </span>
                                    <br>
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
                                    2 attachments
                                  </b>
                                  <tr>
                                    <td>
                                      <table cellspacing=0 cellpadding=0>
                                        <tr>
                                          <td align=center>
                                            <a target=_blank
href="https://user-images.githubusercontent.com/2721307/27966914-f1042aba-6338-11e7-8bc8-92c992009034.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966914-f1042aba-6338-11e7-8bc8-92c992009034.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966914-f1042aba-6338-11e7-8bc8-92c992009034.png">longerTimeWindow.png</a>
                                            </b>
                                            <br/>
                                            259K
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
href="https://user-images.githubusercontent.com/2721307/27966917-f1193dba-6338-11e7-96de-18abc2efa356.png">
                                              <img class=thi
src="https://user-images.githubusercontent.com/2721307/27966917-f1193dba-6338-11e7-96de-18abc2efa356.png">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              <a href="https://user-images.githubusercontent.com/2721307/27966917-f1193dba-6338-11e7-96de-18abc2efa356.png">TickByInput.png</a>
                                            </b>
                                            <br/>
                                            287K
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
