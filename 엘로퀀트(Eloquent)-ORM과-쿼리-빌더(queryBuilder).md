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