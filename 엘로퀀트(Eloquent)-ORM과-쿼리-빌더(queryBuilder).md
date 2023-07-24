엘로퀀트는 Models에 Model 생성 후, Service에서 use 키워드를 통해 import 시키고 아래와 같이 사용한다.
~~~
EX)
use App\Models\User;

Model::all();
~~~

쿼리빌더는 DB Facades를 통해 사용이 가능하며, Service에서 use 키워드를 통해 import 시키고 아래와 같이 사용한다. 
~~~
EX)
use Illuminate\Support\Facades\DB;

DB::table('users')->get();
DB::select('select * from test.users'); // 권장하지 않음
~~~

* 반환 형식은 약간의 차이가 있는데 엘로퀀트의 경우 해당 모델의 Collection 형태로 반환되고, 쿼리빌더의 경우 stdClass 객체의 배열 형태로 반환 된다.
* 개인적으로 stdClass는 사용하기에 다소 불편하여 Resource라는 클래스를 통해 DB 데이터 반환 형식을 표준화 시켜 사용하는 편이다.
