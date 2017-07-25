## Optional 使用
`
Optional<User> user = Optional.ofNullable(u);  

// 针对获取对象层面  

user.orElse(null);  

// 针对对象中的属性获取  

user.map(t -> t.getName).orElseGet(() -> getNameTemp());  

public String getNameTemp(){  

    return "zuston";  

}
`