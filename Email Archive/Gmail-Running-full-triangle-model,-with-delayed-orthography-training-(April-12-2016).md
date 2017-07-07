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
                  question about running full triangle model, with delayed orthography training
                </b>
              </font>
              <br>
              <font size=-1 color=#777>
                21 messages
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
                Tue, Apr 12, 2016 at 4:43 PM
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
                                    <div>
                                      <div>
                                        Hi Lang,
                                        <br>
                                        <br>
                                      </div>
                                      When you were running the full triangle model in the past, I remember that you froze the weights going to and from orthography areas, essentially reducing back to the phon-sem model for a time. Two questions. First, is there a reason why you froze/unfroze rather than lesioned/healed? I do not understand the difference between these operations. I&#39;m planning to freeze and unfreeze, but was just wondering. Second, how far did you train the phon-sem before introducing orthography? I am sure I can dig out an old script, but if you happen to see this quickly and you remember it might save me a couple minutes...
                                      <br>
                                      <br>
                                    </div>
                                    Thanks!
                                    <font color=#888888>
                                      <br>
                                      <br>
                                    </font>
                                  </div>
                                  <font color=#888888>
                                    Chris
                                    <br>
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
                Tue, Apr 12, 2016 at 4:50 PM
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
                                So I freeze the weights between phone and ortho initially to train the phon and ortho separately without interfering with
                                <span>
                                </span>
                                 each other. Then after this so called &quot;pre training&quot; is done I train the mapping between phon and ortho. If we lesion the weights, in lens there is an issue that you can heal the units but not the weights. Reconnecting them creates other problems like changing the connecting patterns. About how far I went for pretraining, I used 90% and 95% accuracy on all training items. Hopefully, these help.
                                <div>
                                  <br>
                                </div>
                                <div>
                                  Lang
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
                                  </div>
                                </div>
                                <font color=#888888>
                                  <br>
                                  <br>
                                  --
                                  <br>
                                  <div dir="ltr">
                                    Wish you happy always!
                                    <br>
                                    <br>
                                    Lang Chen
                                    <br>
                                    <br>
                                    Stanford Cognitive and Systems Neuroscience Lab
                                    <div>
                                      Stanford University School of Medicine
                                    </div>
                                    <div>
                                      1070 Arastradero Rd. Suite 220
                                    </div>
                                    <div>
                                      Palo Alto, CA 94304
                                    </div>
                                  </div>
                                  <br>
                                </font>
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
                Tue, Apr 12, 2016 at 4:59 PM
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
                                    Great, thanks! By that description, it sounds like you trained a model like A, and then like B in the attached (where missing connections in the diagram are frozen). Is that correct?
                                    <br>
                                  </div>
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
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td align=center>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=1540b32a285e0210&amp;attid=0.1&amp;disp=inline&amp;realattid=f_imxm4lf90&amp;safe=1&amp;zw">
                                          <img class=thi src="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=1540b32a285e0210&amp;attid=0.1&amp;disp=thd&amp;realattid=f_imxm4lf90&amp;safe=1&amp;zw">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          model_diagram.png
                                        </b>
                                        <br/>
                                        119K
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
                Tue, Apr 12, 2016 at 5:00 PM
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
                                  (where the diagrams also omit attractors, bias, and input units...)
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
                Tue, Apr 12, 2016 at 5:02 PM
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
                                Correct. But if all three, sem, ortho and phon are involved, I did pretraining on sem as well. This idea is following Harm and Seidenberg 2004. They have a more detailed illustration about how the full triangle model was trained progressively. 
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
                Tue, Apr 12, 2016 at 5:03 PM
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
                                  Ok, I&#39;ll look it up! Thanks!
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
                Tue, Apr 12, 2016 at 5:10 PM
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
                                The length of the paper is daunting but the diagrams are doing a good job of illustration.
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
                Tue, Apr 12, 2016 at 5:48 PM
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
                                    Alright, in returning to that paper, it seems that the &quot;pressure to learn rapidly&quot; is important. It seems that the default in lens is to compute error at every tick, which means that arriving at the solution more quickly will reduce error over the trial. That is to say, is seems that Lens applies this pressure by default. Am I thinking about this properly?
                                    <br>
                                    <br>
                                  </div>
                                  Thanks for all the help.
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Apr 13, 2016 at 5:09 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  <div>
                                    <div>
                                      <div>
                                        <div>
                                          <div>
                                            <div>
                                              <div>
                                                Hi Lang,
                                                <br>
                                                <br>
                                              </div>
                                              Sorry to keep bugging you... it turns out your original scripts are on a drive that is not hooked up to my lab machine in Madison (and I don&#39;t have the files with me here at Purdue) and so I cannot just look at what you did before. I am having trouble when it comes to fitting the model with frozen weights.
                                              <br>
                                              <br>
                                            </div>
                                            Here is my network file:
                                            <a href="http://pastebin.com/0HWrjg7g" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://pastebin.com/0HWrjg7g&amp;source=gmail&amp;ust=1499525408772000&amp;usg=AFQjCNGtalBDNW3za0BSpZ_6cgbwSr-72A">
                                              http://pastebin.com/0HWrjg7g
                                            </a>
                                            <br>
                                            <br>
                                          </div>
                                          And here is how I am trying to train it with frozen weights. Note that the example file I am using to train it has no orthography input:
                                          <a href="http://pastebin.com/6g51ZvPi" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://pastebin.com/6g51ZvPi&amp;source=gmail&amp;ust=1499525408772000&amp;usg=AFQjCNF4qHyVS-wrOpDuuK1WWtYz6wQcZQ">
                                            http://pastebin.com/6g51ZvPi
                                          </a>
                                          <br>
                                          <br>
                                        </div>
                                        I remember that there are some fiddly issues that can lead to error not being propagated correctly, which can cause the model to not learn. I am experiencing that, but I cannot tell why.
                                        <br>
                                        <br>
                                      </div>
                                      I&#39;m attaching the example file, but I am hoping that you have some ideas off the top of your head and I am not asking you to do forensics on the model... I am just stumped and hoping you might be able to nudge me in the right direction.
                                      <br>
                                      <br>
                                    </div>
                                    Thanks!
                                    <font color=#888888>
                                      <br>
                                      <br>
                                    </font>
                                  </div>
                                  <font color=#888888>
                                    Chris
                                    <br>
                                  </font>
                                  <div>
                                    <div>
                                      <div>
                                        <div>
                                          <div>
                                            <br>
                                          </div>
                                          <div>
                                            PS: I am cc-ing Tim just in case he has ideas... Thank you!
                                            <br>
                                          </div>
                                          <div>
                                            <br>
                                          </div>
                                        </div>
                                      </div>
                                    </div>
                                  </div>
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
                                <td>
                                  <table cellspacing=0 cellpadding=0>
                                    <tr>
                                      <td>
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=154106249c63d87a&amp;attid=0.1&amp;disp=attd&amp;realattid=f_imz1szpe0&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/generic.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          train_NoOrtho.ex
                                        </b>
                                        <br/>
                                        3045K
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
                Wed, Apr 13, 2016 at 5:14 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  Ah... could it have something to do with the order that I am wiring up the triangle connections? The model seems to be learning when I do not freeze any weights, so it seems like it has to be related to error wanting to flow that way and not being able to.  (the whole network file is here:
                                  <a href="http://pastebin.com/0HWrjg7g" target="_blank" data-saferedirecturl="https://www.google.com/url?hl=en&amp;q=http://pastebin.com/0HWrjg7g&amp;source=gmail&amp;ust=1499525408781000&amp;usg=AFQjCNGdjatmVGbdC42tuETD2ytx3Mxnhg">
                                    http://pastebin.com/0HWrjg7g
                                  </a>
                                  )
                                  <br>
                                  <br>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      # Triangle connections
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      connectGroups OrthOutput Hidden_OrthPhon -projection FULL -mean 0 -range 0.1 -bidirectional
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      connectGroups OrthOutput Hidden_OrthSem -projection FULL -mean 0 -range 0.1 -bidirectional
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      connectGroups PhonOutput Hidden_OrthPhon -projection FULL -mean 0 -range 0.1 -bidirectional
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      connectGroups PhonOutput Hidden_PhonSem -projection FULL -mean 0 -range 0.1 -bidirectional
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                  </span>
                                  <div>
                                    <span style="font-family:monospace,monospace">
                                      connectGroups SemOutput Hidden_OrthSem -projection FULL -mean 0 -range 0.1 -bidirectional
                                    </span>
                                  </div>
                                  <span style="font-family:monospace,monospace">
                                    connectGroups SemOutput Hidden_PhonSem -projection FULL -mean 0 -range 0.1 -bidirectional
                                  </span>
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
                Wed, Apr 13, 2016 at 5:31 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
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
                                Let me take a look at this when I get to the office!
                                <font color=#888888>
                                  <div>
                                    <br>
                                  </div>
                                </font>
                                <div>
                                  <font color=#888888>
                                    Lang
                                  </font>
                                  <div style='padding:5 0'>
                                    <font size=1 color=#888888>
                                      [Quoted text hidden]
                                    </font>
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
                Wed, Apr 13, 2016 at 5:38 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  Thank you!!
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
                Wed, Apr 13, 2016 at 6:15 PM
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
                                  To answer your last question yesterday, it is a good one and I am sure that I have the final answer. Harm &amp; Seidenberg used c library to implement the models, so I assume that they wrote their own algorithms for calculating the errors. I can check about the details on how they did that and what they meant about the &quot;pressure&quot;. In lens, I think you are right that the error was calculated at every tick, but when the weights were updated can be controlled by the batch mode. Also, I think whether the model can arrive at the solution quickly should depend on other factors as well, such as learning rate, momentum, error radius etc. So I guess on the error propagation part, it is very likely that LENS has done the job about the &quot;pressure&quot;. But there are other things we could even push the &quot;pressure&quot; more if we want. 
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I hope that this helps with some clarification and clarity.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Let me work on the problem you have today.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <br>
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Apr 13, 2016 at 6:36 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;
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
                                  I see that in your training script, you did this for freezing the weights:
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      <br>
                                    </span>
                                  </div>
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      freezeWeights -g {Hidden_OrthPhon Hidden_OrthSem OrthOutput}
                                    </span>
                                  </div>
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      <br>
                                    </span>
                                  </div>
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      Because you define a group list, all the weights &quot;going into&quot; these layers will be frozen, but not those &quot;coming out&quot;.
                                    </span>
                                  </div>
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      <br>
                                    </span>
                                  </div>
                                  <div>
                                    <span style="color:rgb(51,51,51);font-family:Consolas,Menlo,Monaco,&#39;Lucida Console&#39;,&#39;Liberation Mono&#39;,&#39;DejaVu Sans Mono&#39;,&#39;Bitstream Vera Sans Mono&#39;,monospace,serif;font-size:12px;line-height:24px">
                                      Therefore, if you want to avoid training ortho-phon mappings during the pre-training, you should do something like the following beside what you already have:
                                    </span>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    <div>
                                      <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                        <span style="font-size:12px;line-height:24px">
                                          <span style="white-space:pre-wrap">

                                          </span>
                                          freezeWeights -g phon -t Hidden_OrthPhon
                                        </span>
                                      </font>
                                    </div>
                                    <div>
                                      <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                        <span style="font-size:12px;line-height:24px">
                                          <span style="white-space:pre-wrap">

                                          </span>
                                          freezeWeights -g orth -t Hidden_OrthPhon
                                        </span>
                                      </font>
                                    </div>
                                  </div>
                                  <div>
                                    <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                      <span style="font-size:12px;line-height:24px">
                                        <br>
                                      </span>
                                    </font>
                                  </div>
                                  <div>
                                    <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                      <span style="font-size:12px;line-height:24px">
                                        Do the same thing for freezing weights going into *and* coming out Hidden_OrthSem as well (maybe you also have Hidden_PhonSem?).
                                      </span>
                                    </font>
                                  </div>
                                  <div>
                                    <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                      <span style="font-size:12px;line-height:24px">
                                        <br>
                                      </span>
                                    </font>
                                  </div>
                                  <div>
                                    <font color="#333333" face="Consolas, Menlo, Monaco, Lucida Console, Liberation Mono, DejaVu Sans Mono, Bitstream Vera Sans Mono, monospace, serif">
                                      <span style="font-size:12px;line-height:24px">
                                        This is what I think you need now.
                                      </span>
                                    </font>
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    After pre-training, thawWeights in the same way.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    I attached the LENS files I have for the full triangle models as well so you can cross-check! Let me know if you encounter other problems.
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
                                          <td>
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=15410b26c0061a11&amp;attid=0.1&amp;disp=attd&amp;realattid=f_imz52jkw1&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/generic.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              training_SAE_FullTri_3k.tcl
                                            </b>
                                            <br/>
                                            7K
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
                                            <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=15410b26c0061a11&amp;attid=0.2&amp;disp=attd&amp;realattid=f_imz52jlg2&amp;safe=1&amp;zw">
                                              <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/generic.gif">
                                            </a>
                                          </td>
                                          <td width=7>
                                          </td>
                                          <td>
                                            <b>
                                              SAE_AAE_Full_Triangle.in
                                            </b>
                                            <br/>
                                            2K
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
                Wed, Apr 13, 2016 at 6:39 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  Thank you! That sounds right to me. I&#39;ll give it a shot.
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Apr 13, 2016 at 6:41 PM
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
                                    <div>
                                      <div>
                                        Thanks a lot Lang. I have some thoughts about your response about promoting &quot;rapid responses&quot; from the model.
                                        <br>
                                        <br>
                                      </div>
                                      You are right that weight updates are applied after each batch and not after each item or each point in time. But, my thinking was this: because error accumulates tick-by-tick, one way to reduce error overall is arriving at the solution at an earlier tick and holding the solution active. You can minimize error by either getting more items correct, or by getting them right earlier in a trial. Because Lens is just trying to minimize error, in general, it seems (intuitively) that both of these pressures should be in effect.
                                      <br>
                                      <br>
                                    </div>
                                    The second part of your response, having to do with learning rate and momentum seems like a different definition of &quot;quickly&quot;. That&#39;s quick learning, and I think the pressure is about promoting quick responses.
                                    <br>
                                    <br>
                                  </div>
                                  The error radius, though, seems like it might let solutions be obtained more quickly... but I feel like that might just affect whether error on a tick is small or whether it is zero, and so maybe that wont make for faster responses either.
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
                  Chris Cox
                </b>
                &lt;cox.crc@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Apr 13, 2016 at 6:45 PM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Lang Chen &lt;halleycl@gmail.com&gt;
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
                                  <div>
                                    <div>
                                      Just adding this as a note to self that might be useful for others because it&#39;s kind of counter intuitive... at least it was to me.
                                      <br>
                                      <br>
                                    </div>
                                    The -t flag in the freezeWeights command stands for type. I thought type was something magical like INPUT or OUTPUT or BIAS, but in fact:
                                    <br>
                                    <br>
                                  </div>
                                  &gt; connectGroups documentation states that:
                                  <br>
                                  <div>
                                    &gt; By default the links in the new projection will have a type with the
                                    same name as the sending group. This can be overridden by specifying a
                                    different link type.
                                    <br>
                                    <br>
                                  </div>
                                  <div>
                                    So, that is why what Lang wrote above will work. Awesome.
                                    <br>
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Wed, Apr 13, 2016 at 7:19 PM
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
                                  First, I need some clarification, but I think you are asking an very interesting question that may beyond what I can answer. :)
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    In previous email, you said &quot;pressure to learn rapidly&quot; so I was thinking about learning or training procedures so that other factors like error radius and learning rate may influence for obvious reasons in how the error feedback is provided and used. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    But here, you mentioned something more interesting &quot;rapid responses&quot;. I think that these two relate but still can differ. Mostly, I observed that the more you train, the earlier (at an earlier tick) the &quot;rapid response&quot; (as an &quot;satisfying&quot; solution) is achieved. But I am not quite sure about the reversed part.  My thinking is, for example, the error for a *single* item is calculated every tick, if model is pressured to learn it and get closer to the target pattern (which will be never achieved though), the model can get a &quot;satisfying&quot; solution (a rapid response) pretty quickly, and the training also can be done early. But exactly how thy &quot;satisfying&quot; solution is achieved and whether the &quot;training&quot; is *done*, depend on training parameters. Because the output can never reach the target, so teaching signal can be always provided unless parameters like error radius is used.  And when we train the models on large corpus, a good solution will be based accuracy or network total errors across many items, so I guess most of the time, we ask the model to minimize error by getting more items correct (inarguable?). In LENS, though, your thinking is right that it is doing both, like you said &quot;
                                    <span style="font-size:12.8px">
                                      You can minimize error by either getting more items correct,&quot; and also try &quot;getting them right earlier in a trial
                                    </span>
                                    &quot;. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Then the question I think you may be asking, but I don&#39;t have a response for, is how LENS achieves this. Then I guess that we need to check the algorithms like cross entropy and sum squared and see how exactly the errors are calculated and used to adjust the weights.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Understanding these questions can greatly help us simulating RT measures in the model, which will be something really interesting to tackle!
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Hopefully, my thoughts can stimulate some more profound thinking of yours.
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
                Wed, Apr 13, 2016 at 8:39 PM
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
                                    <div>
                                      <div>
                                        Hey Lang,
                                        <br>
                                        <br>
                                      </div>
                                      Ah you are right, I did write &quot;pressure to
                                      <b>
                                        learn
                                      </b>
                                      rapidly&quot;. That was a critical mistake on my part, I really meant &quot;pressure to learn
                                      <i>
                                        to respond
                                      </i>
                                      rapidly&quot;. Oops!
                                      <br>
                                      <br>
                                    </div>
                                    All your insight on the issue is useful. I agree that this is an interesting distinction that doesn&#39;t get much play in the Lens manual and would be cool to work out more concretely.
                                    <font color=#888888>
                                      <br>
                                      <br>
                                    </font>
                                  </div>
                                  <font color=#888888>
                                    Chris
                                    <br>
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
                Wed, Apr 13, 2016 at 11:41 PM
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
                                    <div>
                                      Ah... well, I think that freezing weights might be partly broken in my revised lens code... not happy about that at all...
                                      <br>
                                      <br>
                                    </div>
                                    But, I did learn something cool. You can assign links a custom type as you create them with connectGroups, and then freeze/thaw them as a coherent set. So I typed everything coming or going from orthography units OrthPath and it should make it possible to freeze with freezeWeights -type OrthPath, etc.
                                    <br>
                                    <br>
                                  </div>
                                  I&#39;ll let you know if I&#39;m able to debug my problems... I am getting errors when I try to freeze, but its fine running the equivalent thaw commands.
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
                Wed, Apr 13, 2016 at 11:48 PM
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
                                  Sorry to hear that. And yes, you can define your own link type, which I should have mentioned! I used it for the simulation in my dissertation, when I want to damage all weights associated with sem_hub but don&#39;t want to do the lesion procedure on multiple layers in many command lines. So it is the way to go, and you will find it convenient when you want to lesion them as well!
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    keep me posted of the bug. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    One dummy method I usually use is to run a few updates on the LENS console and then eyeballing whether the frozen and free weights behave in the way they are supposed to. But I guess when you run on Condor, there is another layer of complexity you need to deal with. :)
                                  </div>
                                  <font color=#888888>
                                    <div>
                                      <br>
                                    </div>
                                    <div>
                                      L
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
                      </table>
        </table>
      </div>
    </div>
  </body>
</html>
