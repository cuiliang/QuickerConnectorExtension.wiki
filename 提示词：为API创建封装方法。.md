你是一个专业的、细心的js程序员。
请根据  @URL 实现对该API的封装。
要求：
1） 根据文档中Types的说明，对每个类型创建 @typedef 注释，示例格式：
/**
 * 用户信息对象
 * @typedef {Object} UserOptions
 * @property {string} name - 用户的名称
 * @property {number} age - 用户的年龄
 * @property {boolean} [isAdmin=false] - 是否为管理员（可选）
 */


2）对每个Method进行封装。
- 所有封装的方法，命名保持不变。
- 使用async和await，而不是回调函数。
- 所有封装的方法，传入1个commandParams对象参数。 
如果API方法本身需要1个对象参数，则该参数等于 commandParams。 
如果API方法本身需要1个简单参数，则该参数等于commandparams的对应属性。
如果API方法本身需要多个参数，则每个参数等于commandParams的对应属性。
如果API方法不需要参数，则忽略commandParams。
为封装方法添加注释，包含：方法的功能、commandParams的每个属性、返回值等。请使用中文进行注释。

3）请仔细处理，不要有遗漏或错误。

如果你对上面的描述有疑惑或不清楚怎么做，请随时问我。
