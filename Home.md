用法很简单：

`lv = (ListView) findViewById(R.id.list);`
        `mDatas = new ArrayList<>();`
        `initData();`
        `MyTreeAdapter myTreeAdapter = null;`
        `try {`
            `myTreeAdapter = new MyTreeAdapter(lv, this, mDatas, 10);`
        `} catch (IllegalAccessException e) {`
            `e.printStackTrace();`
        `}`
        `lv.setAdapter(myTreeAdapter);`

`private void initData() {`
        `// id , pid , label , 其他属性`
        `mDatas.add(new FileBean(1, 0, "文件管理系统"));`
        `mDatas.add(new FileBean(2, 1, "游戏"));`
        `mDatas.add(new FileBean(3, 1, "文档"));`
        `mDatas.add(new FileBean(4, 1, "程序"));`
        `mDatas.add(new FileBean(5, 2, "war3"));`
        `mDatas.add(new FileBean(6, 2, "刀塔传奇"));`

        `mDatas.add(new FileBean(7, 4, "面向对象"));`
        `mDatas.add(new FileBean(8, 4, "非面向对象"));`

        `mDatas.add(new FileBean(9, 7, "C++"));`
        `mDatas.add(new FileBean(10, 7, "JAVA"));`
        `mDatas.add(new FileBean(11, 7, "Javascript"));`
        `mDatas.add(new FileBean(12, 8, "C"));`
    `}`

Adapter 继承 TreeListViewAdapter，实现getConvertView即可：
`@Override`
    `public View getConvertView(Node node, int position, View convertView, ViewGroup viewGroup) {`
        `ViewHolder viewHolder = null;`
        `if (convertView == null) {`
            `convertView = mLayoutInflater.inflate(R.layout.tree_item, viewGroup, false);`
            `viewHolder = new ViewHolder();`
            `viewHolder.imageView = (ImageView) convertView.findViewById(R.id.iv_icon);`
            `viewHolder.textView = (TextView) convertView.findViewById(R.id.tv_name);`
            `convertView.setTag(viewHolder);`
        `} else {`
            `viewHolder = (ViewHolder) convertView.getTag();`
        `}`
        `if (node.getIcon() == -1) {`
            `viewHolder.imageView.setVisibility(View.INVISIBLE);`
        `} else {`
            `viewHolder.imageView.setVisibility(View.VISIBLE);`
            `viewHolder.imageView.setImageResource(node.getIcon());`
        `}`
        `viewHolder.textView.setText(node.getName());`
        `return convertView;`
    `}`

    `private final class ViewHolder {`
        `ImageView imageView;`
        `TextView textView;`
    `}`
