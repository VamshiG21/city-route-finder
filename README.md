const MAX=15,INF=Infinity,$=id=>document.getElementById(id);
const city=['Bengaluru','Mysuru','Tumakuru','Hassan','Mangaluru','Shivamogga','Davanagere','Hubballi','Belagavi','Ballari'];
const pos=[[550,400],[350,490],[450,340],[280,390],[70,410],[170,270],[290,210],[170,120],[80,45],[450,130]];
const spare=[[300,50],[560,240],[60,200],[180,490],[560,70]];
const g=Array.from({length:MAX},(_,i)=>Array.from({length:MAX},(_,j)=>i===j?0:INF));
const road=(u,v,k)=>g[u][v]=g[v][u]=k;
[[0,1,145],[0,2,70],[0,3,185],[0,9,310],[1,3,120],[2,3,130],[2,6,215],[3,4,170],[3,5,190],[4,5,250],[5,6,55],[6,7,140],[6,9,150],[7,8,100],[7,9,190]].forEach(r=>road(...r));
let frames=[],at=-1,timer=null;
const nbrs=u=>city.map((_,v)=>v).filter(v=>v!==u&&g[u][v]<INF);
const key=(u,v)=>Math.min(u,v)+'-'+Math.max(u,v);
const names=a=>a.map(i=>city[i]).join(', ')||'empty';

function trace(kind,s,t){
  const out=[],done=new Set(),tree=[],prev=[];
  const snap=(cur,note,extra={})=>out.push({cur,note,done:new Set(done),edges:new Set(tree),...extra});
  if(kind==='d'){
    const dist=city.map(()=>INF);dist[s]=0;
    for(;;){
      let u=-1;city.forEach((_,i)=>{if(!done.has(i)&&(u<0||dist[i]<dist[u]))u=i});
      if(u<0||dist[u]===INF)break;
      done.add(u);if(prev[u]!==undefined)tree.push(key(u,prev[u]));
      const changed=[];
      for(const v of nbrs(u))if(!done.has(v)&&dist[u]+g[u][v]<dist[v]){dist[v]=dist[u]+g[u][v];prev[v]=u;changed.push(v)}
      snap(u,`Pick ${city[u]}, the closest unvisited city (${dist[u]} km). Distances updated: ${names(changed)}.`,{dist:[...dist]});
    }
    if(dist[t]===INF)snap(-1,`No route exists between ${city[s]} and ${city[t]}. Add a road to connect them.`,{dist});
    else{
      const path=[t];while(path[0]!==s)path.unshift(prev[path[0]]);
      out.push({cur:-1,done:new Set(path),edges:new Set(path.slice(1).map((v,i)=>key(v,path[i]))),dist,note:`Shortest route: ${path.map(i=>city[i]).join(' → ')}. Total ${dist[t]} km.`});
    }
  }else{
    const bfs=kind==='b',box=[[s,-1]],seen=new Set([s]),order=[];
    while(box.length){
      const [u,p]=bfs?box.shift():box.pop();
      if(done.has(u))continue;
      done.add(u);order.push(u);if(p>=0)tree.push(key(u,p));
      const list=nbrs(u);
      if(bfs){for(const v of list)if(!seen.has(v)){seen.add(v);box.push([v,u])}}
      else for(const v of list.reverse())if(!done.has(v))box.push([v,u]);
      snap(u,`Visit ${city[u]}. ${bfs?'Queue (front first)':'Stack (top last)'}: ${names(box.map(x=>x[0]))}.`);
    }
