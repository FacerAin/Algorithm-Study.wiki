~~~

vector<int> dijkstra(int src){
	vector<int> dist(N+1,INF);
	dist[src] = 0;
	priority_queue<pair<int,int>> pq;
	pq.push(make_pair(0,src));
	while(!pq.empty()){
		int cost = -pq.top().first;
		int here = pq.top().second;
		
		pq.pop();
		if(dist[here] < cost){//이미 방문한 정점 (중복) 처리
			continue;
		} 
		for(int i = 0; i < adj[here].size(); i++){
			int there = adj[here][i].first;
			int nextDist = cost + adj[here][i].second;
			if(dist[there] > nextDist){//dist 갱신
				dist[there] = nextDist;
				
				
				pq.push(make_pair(-nextDist, there));
			}
		}
	}
	return dist;
}

~~~