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
                  preliminary results from the simulation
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
                  Lang Chen
                </b>
                &lt;halleycl@gmail.com&gt;
              </font>
            </td>
            <td align=right>
              <font size=-1>
                Sun, May 18, 2014 at 2:27 AM
              </font>
              <tr>
                <td colspan=2>
                  <font size=-1 class="recipient">
                    <div>
                      To: Chris Cox &lt;cox.crc@gmail.com&gt;, &quot;Maryellen C. MacDonald&quot; &lt;mcmacdonald@wisc.edu&gt;, M Seidenberg &lt;seidenberg@wisc.edu&gt;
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
                                  Hi Mark, Maryellen, and Chris,
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                        It took a little bit longer than I thought, but the recent round of simulation is done! I just pulled out some preliminary results to entertain your weekend (hopefully!). 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                        In the attached spreadsheet file, you will see the total training time comparison of three versions of the Phon-Sem model. The general training procedure for all three versions is the same: pretraining on sem_only and phon_only independently in the phase 1, and training on the cross-mappings from both directions (sem-&gt;phon and phon-&gt;sem) as well as retaining knowledge of the sem_only and phon_only examples. Once the model achieved 95% of all training exemplars(again, phase 1: sem_only and phon_only; phase 2: sem-&gt;phon, phon-&gt;sem, sem_only, and phon_only), the training is terminated for each phase.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                        In the first spreadsheet, the blue bars showed the # of training epochs in the previous version of the SP model where there were 500 high frequency words without homophones in SAE. It is clear that phase 2 training took longer because of the inclusion of cross-mapping examples. For the red bars, they are the 500 words in SAE we created this time: the frequency band is much wider and there are 20+ homophones included. Obviously, it took much longer to achieve the same 95% accuracy in this version. Interestingly, the same model architecture trained with the same 500 words in AAE (green bars) took comparable epochs in the first phase, but spend way much longer time in the second phase to achieve the 95% accuracy. I assume this results from the increased number of homophones in the AAE and the difficulty to learn the mapping from the same Phon representations onto quite different Sem representations.
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                       The second spreadsheet shows the overall accuracy of different types of exemplars, namely, sem_only, phon_only, sem-&gt;phon, and phon-&gt;sem in both phases. The overall patterns in the first phase look quite similar for the SAE and AAE models: learning to hold the phonological patterns is much easier than the sem patterns because there are more structures in phon patterns than in the sem patterns. In the second phase, both models retain high accuracy for the pretrained exemplars of sem_only and phon_only representations, and learning sem-&gt;phon is indeed easier and faster than learning phon-&gt;sem in both models. If we only allow the same amount of training time for the SAE and AAE models in training (the second row of figures), it is clear that the AAE model really struggled on the phon-&gt;sem examples, although the difference is like 85% vs. 80%. In order to achieve similar accuracy, however, the AAE model need doubled time (the figure in the third row).
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                        I think everything looks pretty reasonable and promising, and we will coordinate with Chris to pull out data for individual items and we should talk some time next week. Let me know if you need any clarification. 
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Cheers,
                                  </div>
                                  <div>
                                    <br>
                                  </div>
                                  <div>
                                    Lang   
                                  </div>
                                  <font color=#888888>
                                    <div>
                                       
                                    </div>
                                    <div>
                                          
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
                                        <a target=_blank href="?ui=2&amp;ik=a73c7dfe88&amp;view=att&amp;th=1460cf0af56c952d&amp;attid=0.1&amp;disp=attd&amp;realattid=f_hvbnyzdf0&amp;safe=1&amp;zw">
                                          <img width=16 height=16 src="https://ssl.gstatic.com/ui/v1/icons/mail/images/xls.gif">
                                        </a>
                                      </td>
                                      <td width=7>
                                      </td>
                                      <td>
                                        <b>
                                          <a href="https://github.com/crcox/aae/files/1131613/AAE_SAE_ALL_together.xlsx">AAE_SAE_ALL_together.xlsx</a>
                                        </b>
                                        <br/>
                                        81K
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
