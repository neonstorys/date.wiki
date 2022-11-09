const yobi = new Array("日", "月", "火", "水", "木", "金", "土")
        methods: {
            dateFormat: function (plus) {
                var a = new Date()
                a.setDate(a.getDate() + plus)
                return nowdateFx(a, "s")
            },
            dateFormatBiz: function (plus) {
                var a = new Date()
                a.setDate(a.getDate() + plus - 1)
                do {
                    a.setDate(a.getDate() + 1)
                    var week = a.getDay()
                    week = yobi[week]
                } while ((holiday_jp.between(a, a).length !== 0) || ((week == "土") || (week == "日")))
                a = new Date(a)
                return nowdateFx(a, "s")
            },
        },

    function nowdateFx(d, type) {
        var hiduke = new Date(d)
        var year = hiduke.getFullYear()
        var month = hiduke.getMonth() + 1
        var week = hiduke.getDay()
        var day = hiduke.getDate()
        if (type == "g") {
            return year + "年" + month + "月" + day + "日 " + yobi[week] + "曜日"
        } else if (type = "s") {
            return year + "/" + month + "/" + day + " (" + yobi[week] + ")"
        }
    }