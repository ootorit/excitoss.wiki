Welcome to the excitoss wiki!

##kinectV1 extended mode
ofxKinect.cppの88行目　setDepthClipping(取得開始距離、取得終端距離）　で設定(mm)。
デフォルトだと500mm,4000m

##ofMap
kinectの値を輝度にマッピングする時にも使われている関数。
ofMap(value,value_min,value_max,mapping_min,mapping_max)
とすると、value_min〜value_maxの値をとるvalueをmapping_min〜mapping_maxに変換してくれる。
例えば(value,0,1,0,100)　とすると value0.3の時には30に変換してくれる。
