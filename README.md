# busaiku
<html>
 <head>
 <Title>hanage<Title>
 <body>構造体group_info init_groups = { .usage = ATOMIC_INIT(2) };

構造体group_info *groups_alloc(int gidsetsize){

	構造体 group_info *group_info;

	int nブロック;

	整数 i;



	nblocks = (gidsetsize + NGROUPS_PER_BLOCK - 1) / NGROUPS_PER_BLOCK;

	/* 最も少ない1つの間接ポインタを常に指名しますように */

	nblocks = nblocks ? : 1;

	グループ情報= kmalloc(sizeof(*group_info) + nblocks*sizeof(gid_t *), GFP_USER);

	if (!group_info)

		NULLを返します。

	group_info->ngroups = gidsetsize;

	グループ情報->nblocks = nblocks;

	atomic_set(&group_info->usage, 1);



	(gidsetsize <= NGROUPS_SMALL) の場合

		group_info->blocks[0] = group_info->small_block;

	それ以外の｛

		(i = 0; i < nblocks; i++) の場合 {

			gid_t *b;

			b = (void *)__get_free_page(GFP_USER);

			もし (!b)

				out_undo_partial_alloc へ移動します。

			グループ情報ブロック[i] = b;

		}

	}

	group_info を返します。



out_undo_partial_alloc:

	while (--i >= 0) {

		free_page((unsigned long)group_info->blocks[i]);

	}

	kfree(グループ情報);

	NULLを返します。

}



EXPORT_SYMBOL(groups_alloc);



void groups_free(構造体 group_info *group_info)

{

	if (group_info->blocks[0] != group_info->small_block) {

		私nt i;

		fまたは(i = 0;i < グループ情報->nblocks; i++)

			free_page((unsigned long)group_info->blocks[i]);

	}

	kfree(グループ情報);

}



EXPORT_SYMBOL(グループフリー);



/* group_info をユーザー空間配列に公開します */

静的な int groups_to_user(gid_t __user *グループリスト,

			  定数構造体 group_info *group_info)

{

	整数 i;

	シンボルなし整数 count = group_info->ngroups;



	(i = 0; i < group_info->nblocks; i++) の場合 {

		シンボルなし整数 cp_count = min(NGROUPS_PER_BLOCK, count);

		シンボルなし整数 len = cp_count * sizeof(*grouplist);



		if (copy_to_user(グループリスト、グループ情報->ブロック[i]、長さ))

			-EFAULTを返します。



		グループリスト += NGROUPS_PER_BLOCK;

		カウント -= cp_count;

	}

	0を返します。

}



/* ユーザー空間配列から group_info を設定 - すでに割り当てられている必要があります */

静的int groups_from_user(構造体group_info *group_info,

    gid_t __user *グループリスト)

{

	整数 i;

	シンボルなし整数 count = group_info->ngroups;



	(i = 0; i < group_info->nblocks; i++) の場合 {

		シンボルなし整数 cp_count = min(NGROUPS_PER_BLOCK, count);

		シンボルなし整数 len = cp_count * sizeof(*grouplist);



		if (copy_from_user(group_info->blocks[i], grouplist, len))

			-EFAULTを返します。



		グループリスト += NGROUPS_PER_BLOCK;

		カウント -= cp_count;

	}

	0を返します。

}



/* シンプルなシェルソート */

静的void groups_sort(構造体group_info *group_info)

{

	intベース、最大、ストライド;

	int gidsetsize = group_info->ngroups;



	(ストライド = 1; ストライド < gidsetsize; ストライド = 3 * ストライド + 1)

		; /* 何もない */

	ストライド /= 3;



	while (ストライド) {

		max = gidsetsize - ストライド;

		(基数 = 0; 基数 < 最大値; 基数++) の場合 {

			int 左 = ベース;

			int right = left + stride;

			gid_t tmp = GROUP_AT(group_info, 右);



			while (left >= 0 && GROUP_AT(group_info, left) > tmp) {

				GROUP_AT(グループ情報、右) =

				    GROUP_AT(グループ情報、左);

				右 = 左;

				左 -= 歩幅;

			}

			GROUP_AT(グループ情報、右) = tmp;

		}

		ストライド /= 3;

	}

}



/* 単純な bsearch */

int groups_search(const struct group_info *group_info, gid_t grp)

{

	unsigned int 左、右;



	if (!group_info)

		0を返します。



	左 = 0;

	右 = グループ情報 ->ngroups;

	（左<右）{

		記号なし整数中央 = 左 + (右 - 左)/2;

		if (grp > GROUP_AT(group_info, mid))

			左 = 中央 + 1;

		今日ない場合 (grp < GROUP_AT(group_info, mid))

			右 = 中央;

		それ以外

			1を返します。

	}

	0を返します。

}



/**

 * set_groups - 資格情報セット内のグループサブスクリプションを変更する

 * @new: 変更する新しく準備された資格情報のセット

 * @group_info: インストールするグループリスト

 *

 * グループサブスクリプションを検証し、有効な場合はセットに挿入します

 *資格情報の。

 */

int set_groups(構造体cred *new、構造体group_info *group_info)

{

	新しいグループ情報を追加します。

	groups_sort(グループ情報);

	get_group_info(グループ情報);

	新しい->グループ情報 = グループ情報;

	0を返します。

}



EXPORT_SYMBOL(グループの設定)



/**

 * set_current_groups - 現在のグループのサブスクリプションを変更する

 * @group_info: 適用するグループリスト

 *

 * グループサブスクリプションを検証し、有効な場合は現在のタスクに適用します

 *セキュリティ記録。

 */

int set_current_groups(構造体 group_info *group_info)

{

	構造体認証 *新規;

	int ret;



	新しい = prepare_creds();

	if (!new)

		-ENOMEMを返します。



	ret = set_groups(新しいグループ、グループ情報);

	戻り値 < 0 の場合

		abort_creds(新規);

		retを返します。

	}



	commit_creds(new) を返します。

}



EXPORT_SYMBOL(最新のグループを設定する);



SYSCALL_DEFINE2(getgroups, int, gidsetsize, gid_t __user *, グループリスト)

{

	const 構造体 cred *cred = current_cred();

	整数 i;



	(gidsetsize < 0)の場合

		-EINVALを返します。



	/* ここでtask_lockを取得する必要はありません。変更できません。 */

	i = cred->group_info->ngroups;

	if (gidsetsize) {

		if (i > gidsetsize) {

			i = -EINVAL;

			出て

		}

		if (groups_to_user(グループリスト, cred->group_info)) {

			i = -EFAULT;

			出て

		}

	}

外：

	を返します。

}



/*

 * SMP: グループはコピーオンライトです。安全に設定できます。

 *別のタスクが干渉します。

 */



SYSCALL_DEFINE2(setgroups, int, gidsetsize, gid_t __user *, グループリスト)

{

	構造体 group_info *group_info;

	int 戻り値;



	if (!nsown_capable(CAP_SETGID))

		-EPERMを返します。

	((記号なし)gidsetsize > NGROUPS_MAX)の場合

		-EINVALを返します。



	group_info = groups_alloc(gidsetsize);

	if (!group_info)

		-ENOMEMを返します。

	retval = groups_from_user(グループ情報、グループリスト);

	if (戻り値) {

		グループ情報を入力します。

		retvalを返します。

	}



	retval = set_current_groups(group_info);

	グループ情報を入力します。



	retvalを返します。

}



/*

 * fsgid/egid であるか、補助グループに属しているかを確認します。

 */

int in_group_p(gid_t grp)

{

	const 構造体 cred *cred = current_cred();

	int 戻り値 = 1;



	if (grp != cred->fsgid)

		retval = groups_search(cred->group_info, grp);

	retvalを返します。

}



EXPORT_SYMBOL(in_group_p);



int in_egroup_p(gid_t grp)

{

	const 構造体 cred *cred = current_cred();

	int 戻り値 = 1;



	if (grp != cred->egid)

		retval = groups_search(cred->group_info, grp);

	retvalを返します。

}
</boby>
</head>
