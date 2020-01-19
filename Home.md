Welcome to the dvb_fpga wiki!

## Test status

* Passing: 456 (76%)
* Failing: 145 (24%)
* Total: 601

| Block name          | Config parameters                                       | Test name                             | Result |
| :---:               | :----                                                   | :----                                 | :---:  |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/2     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/2     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/2     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/2     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/3     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/3     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/3     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/3     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/4     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/4     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/4     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=1/4     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/3     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/3     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/3     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/3     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/5     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/5     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/5     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=2/5     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/4     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/4     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/4     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/4     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/5     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/5     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/5     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=3/5     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=4/5     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=4/5     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=4/5     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=4/5     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=5/6     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=5/6     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=5/6     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=5/6     | slow_slave                            | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=8/9     | back_to_back                          | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=8/9     | both_slow                             | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=8/9     | slow_master                           | pass   |
| axi_bch_encoder     | FrameLength=short, Constellation=8psk, CodeRate=8/9     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/2  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/3  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=1/4  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/3  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=2/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/4  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=3/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=4/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=5/6  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=8/9  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=16apsk, CodeRate=9/10 | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/2  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/3  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=1/4  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/3  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=2/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/4  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=3/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=4/5  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=5/6  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=8/9  | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=32apsk, CodeRate=9/10 | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/2    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/3    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=1/4    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/3    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=2/5    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/4    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=3/5    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=4/5    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=5/6    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=8/9    | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=normal, Constellation=8psk, CodeRate=9/10   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/2   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/3   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=1/4   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/3   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=2/5   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/4   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=3/5   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=4/5   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=5/6   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=16apsk, CodeRate=8/9   | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/2   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/3   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=1/4   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/3   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=2/5   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/4   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=3/5   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=4/5   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=5/6   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=32apsk, CodeRate=8/9   | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/2     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/2     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/2     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/2     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/3     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/3     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/3     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/3     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/4     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/4     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/4     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=1/4     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/3     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/3     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/3     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/3     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/5     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/5     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/5     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=2/5     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/4     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/4     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/4     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/4     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/5     | back_to_back                          | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/5     | both_slow                             | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/5     | slow_master                           | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=3/5     | slow_slave                            | fail   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=4/5     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=4/5     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=4/5     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=4/5     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=5/6     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=5/6     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=5/6     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=5/6     | slow_slave                            | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=8/9     | back_to_back                          | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=8/9     | both_slow                             | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=8/9     | slow_master                           | pass   |
| axi_bit_interleaver | FrameLength=short, Constellation=8psk, CodeRate=8/9     | slow_slave                            | pass   |
| axi_file_compare    | N/A                                                     | test_auto_reset                       | pass   |
| axi_file_compare    | N/A                                                     | test_no_errors_detected, back_to_back | pass   |
| axi_file_compare    | N/A                                                     | test_no_errors_detected, slow_write   | pass   |
| axi_file_compare    | N/A                                                     | test_tdata_error, back_to_back        | pass   |
| axi_file_compare    | N/A                                                     | test_tdata_error, slow_rate           | pass   |
| axi_file_compare    | N/A                                                     | test_tlast_error, back_to_back        | pass   |
| axi_file_compare    | N/A                                                     | test_tlast_error, slow_write          | pass   |
| axi_file_reader     | multiple files, data_width=32                           | back_to_back                          | pass   |
| axi_file_reader     | multiple files, data_width=32                           | slow_read                             | pass   |
| axi_file_reader     | multiple files, data_width=32                           | slow_write                            | pass   |
| axi_file_reader     | multiple files, data_width=8                            | back_to_back                          | pass   |
| axi_file_reader     | multiple files, data_width=8                            | slow_read                             | pass   |
| axi_file_reader     | multiple files, data_width=8                            | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:1                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:1                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:1                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:4                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:4                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:4                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=1:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:4                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:4                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:4                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=2:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=3:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=3:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=3:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=4:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=4:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=4:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=5:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=5:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=5:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=6:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=6:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=6:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=7:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=7:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=7:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:32                  | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:32                  | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:32                  | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:8                   | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:8                   | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=32, ratio=8:8                   | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:1                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:1                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:1                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:4                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:4                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:4                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=1:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:4                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:4                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:4                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=2:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=3:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=3:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=3:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=4:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=4:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=4:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=5:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=5:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=5:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=6:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=6:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=6:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=7:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=7:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=7:8                    | slow_write                            | pass   |
| axi_file_reader     | single file, data_width=8, ratio=8:8                    | back_to_back                          | pass   |
| axi_file_reader     | single file, data_width=8, ratio=8:8                    | slow_read                             | pass   |
| axi_file_reader     | single file, data_width=8, ratio=8:8                    | slow_write                            | pass   |
| axi_stream_delay    | delay=1                                                 | back_to_back_frame                    | pass   |
| axi_stream_delay    | delay=1                                                 | single_word                           | pass   |
| axi_stream_delay    | delay=1                                                 | slow_master                           | pass   |
| axi_stream_delay    | delay=1                                                 | slow_master_and_slave                 | pass   |
| axi_stream_delay    | delay=1                                                 | slow_slave                            | pass   |
| axi_stream_delay    | delay=2                                                 | back_to_back_frame                    | pass   |
| axi_stream_delay    | delay=2                                                 | single_word                           | pass   |
| axi_stream_delay    | delay=2                                                 | slow_master                           | pass   |
| axi_stream_delay    | delay=2                                                 | slow_master_and_slave                 | pass   |
| axi_stream_delay    | delay=2                                                 | slow_slave                            | pass   |
| axi_stream_delay    | delay=8                                                 | back_to_back_frame                    | pass   |
| axi_stream_delay    | delay=8                                                 | single_word                           | pass   |
| axi_stream_delay    | delay=8                                                 | slow_master                           | pass   |
| axi_stream_delay    | delay=8                                                 | slow_master_and_slave                 | pass   |
| axi_stream_delay    | delay=8                                                 | slow_slave                            | pass   |
