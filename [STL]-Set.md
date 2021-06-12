`
#include <set>

	for(int i = 0; i < N; i++){
		int num;
		cin >> num;
		s.insert(num);
	}
	
	for(auto iter = s.begin(); iter != s.end(); iter++){
        cout << *iter << " " ;
    }
`

Key라 불리는 중복 없는 원소들의 집합  
원소는 자동으로 정렬됨.
