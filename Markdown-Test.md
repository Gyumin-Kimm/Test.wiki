## 제목
본문

* 리스트1
* 리스트2

> 인용문

```
import java.util.HashMap;
import java.util.Map;

public class Test_Main_20200826 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// System.out.println("");
		
		String[] participant = {"leo", "kiki", "eden"};
		String[] completion = {"eden", "kiki"};
		
		Map<String, Integer> map = new HashMap<String, Integer>();
		
		//map.put("leo", 5);
		
		for(String a : participant)	map.put(a, 1);
		
		for(String a : completion) {
			if(map.getOrDefault(a, 0) == 1 )
				map.replace(a, 2);
		}
		
		for(String a : participant) {
			if(map.getOrDefault(a, 0) == 1) System.out.println(a);
		}
	}

}
```