# Lame Header

## Extended Lame Header

<table>
  <tr>
    <th>Octet↓, Bit→</th>
    <th>0</th>
    <th>1</th>
    <th>2</th>
    <th>3</th>
    <th>4</th>
    <th>5</th>
    <th>6</th>
    <th>7</th>
  </tr>
  <tr>
    <th>0</th>
    <td colspan="4">revision</td>
    <td colspan="4">vbr_method</td>
  </tr>
  <tr>
    <th>1</th>
    <td colspan="8">lowpass_filter</td>
  </tr>
  <tr>
    <th>2</th>
    <td colspan="8" rowspan="4">track_peak</td>
  </tr>
  <tr>
    <th>3</th>
  </tr>
  <tr>
     <th>4</th>
  </tr>
  <tr>
       <th>5</th>
  </tr>
  <tr>
    <th>6</th>
    <td colspan="8" rowpan="2">track_gain [[Replay Gain Data Format]]</td>
  </tr>
  <tr>
    <th>7</th>
  </tr>  
  <tr>
    <th>8</th>
    <td colspan="8" rowpan="2">album_gain [[Replay Gain Data Format]]</td>
  </tr>
  <tr>
    <th>9</th>
  </tr>
  <tr>
    <th>10</th>
    <td colspan="8">album_gain_adj</td>
  </tr>
  <tr>
    <th>11</th>
    <td colspan="4">encoding_flags</td>
    <td colspan="4">ath_type</td>
  </tr>
  <tr>
    <th>12</th>
    <td colspan="8">bitrate</td>
  </tr>
  <tr>
    <th>13</th>
    <td colspan="8">encoder_delay_start</td>
  </tr>
  <tr>
    <th>14</th>
    <td colspan="4">encoder_delay_start</td>
    <td colspan="4">encoder_padding_end</td>
  </tr>
  <tr>
    <th>15</th>
    <td colspan="8">encoder_padding_end</td>
  </tr>
  <tr>
    <th>16</th>
    <td colspan="2">source_sample_frequency_enum</td>
    <td colspan="1">unwise_setting_used</td>
    <td colspan="3">stereo_mode</td>
    <td colspan="2">noise_shaping</td>
  </tr>
  <tr>
    <th>17</th>
    <td colspan="1">mp3_gain_sign</td>
    <td colspan="7">mp3_gain</td>
  </tr>
  <tr>
    <th>18</th>
     <td colspan="2"></td>
     <td colspan="3">surround_info</td>
     <td colspan="3">preset_used</td>
   </tr>
  <tr>
     <th>19</th>
     <td colspan="8">preset_used</td>
   </tr>
  <tr>
     <th>20</th>
     <td colspan="8" rowspan="4">music_length</td>
   </tr>
  <tr>
     <th>21</th>
   </tr>
  <tr>
     <th>22</th>
   </tr>
  <tr>
     <th>23</th>
  </tr>
  <tr>
     <th>24</th>
     <td colspan="8">music_crc</td>
   </tr>
  <tr>
     <th>25</th>
     <td colspan="8" row-span="2">header_crc</td>
   </tr>
  <tr>
     <th>26</th>
  </tr>
</table>



## References:
* http://gabriel.mp3-tech.org/mp3infotag.html
* https://github.com/quodlibet/mutagen/blob/abd58ee58772224334a18817c3fb31103572f70e/mutagen/mp3/_util.py#L112
