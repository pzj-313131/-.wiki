Welcome to the - wiki!
#define _CRT_SECURE_NO_WARNINGS 1
#include<stdio.h>
int main()
{
	int x =0;
	scanf("%d",&x);
	switch (x)
	{
	case 1:
		printf("星期一啦，你又该学习了，笨蛋！");
			break;
    case 2:
		printf("星期二啦，笨蛋，你昨天已经学习了一天咯，要继续努力啦！");
		break;
	case 3:
	    printf("星期三啦，笨蛋，你已经学习了两天咯，要加油学习哦！");
		break; 
	case 4:
		printf("星期四啦，大笨蛋，还有一天就可以解放咯，为了自由！冲冲冲！");
		break;
	case 5:
		printf("星期五啦，坏蛋，明天就要放假啦，明天要去哪里玩呢？");
		break; 
	case 6:
		printf("星期六啦，笨蛋，可以好好玩耍啦！开心！！！");
		break;
	case 7:
		printf("星期天啦，大笨蛋，还可以在玩半天哦，然后要开始写作业啦，要不然会被老师批评的。");
		break;
	default:
		printf("宝宝，睡糊涂啦！一个星期只有七天的哦");
		break;

	}
	return 0;
}